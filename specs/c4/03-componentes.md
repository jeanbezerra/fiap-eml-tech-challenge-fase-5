# C4 — Nível 3: Componentes

No C4, um diagrama de componentes abre um contêiner por vez. Como a solução possui mais de
um contêiner funcional próprio, este arquivo apresenta quatro vistas: CRM Web, CRM API,
motor de recomendação e execução do pipeline. Os produtos de plataforma sem código de
domínio próprio — PostgreSQL, flagd, MLflow e a stack Grafana — permanecem descritos no
[nível de contêineres](02-conteineres.md).

## 3A. Componentes do `crm-web`

```mermaid
flowchart LR
    browser["Navegador da pessoa operadora"]
    crmapi["CRM API<br/>REST /api/v1"]

    subgraph web["Contêiner crm-web — Angular + Nginx"]
        nginx["Nginx<br/>arquivos estáticos, fallback da SPA,<br/>health e proxy reverso"]
        shell["App Shell e Router<br/>layout, navegação e rotas"]
        oportunidades["Feature Oportunidades<br/>busca, elegibilidade, recomendação,<br/>feedback e histórico"]
        configuracoes["Feature Configurações<br/>rascunho, revisão, ativação<br/>e rollback operacional"]
        client["CrmApiService<br/>cliente HTTP tipado, timeout<br/>e tradução de erros"]
        ui["Shared UI + ThemeService<br/>wrappers Fluent, ícones, ajuda,<br/>tema, responsividade e acessibilidade"]
        models["Modelos de apresentação<br/>contratos TypeScript do CRM"]
    end

    browser -->|HTTP :80| nginx
    nginx -->|entrega SPA| shell
    shell --> oportunidades
    shell --> configuracoes
    oportunidades --> ui
    configuracoes --> ui
    oportunidades --> client
    configuracoes --> client
    client --> models
    client -->|HTTP relativo /api| nginx
    nginx -->|proxy /api e /actuator| crmapi

    classDef application fill:#0f6cbd,stroke:#0b4a7f,color:#ffffff;
    classDef component fill:#e8f1fb,stroke:#0f6cbd,color:#242424;
    classDef external fill:#f5f5f5,stroke:#616161,color:#242424;
    class nginx,shell,oportunidades,configuracoes,client,ui,models component;
    class browser,crmapi external;
```

O navegador sempre entra pelo Nginx. Isso mantém o endereço público único, evita CORS na
operação normal e impede o frontend de acessar diretamente PostgreSQL, `flagd` ou o motor
Python.

## 3B. Componentes do `crm-api`

```mermaid
flowchart TB
    web["CRM Web / consumidor REST"]
    postgres[("PostgreSQL — schema crm")]
    motor["Motor FastAPI<br/>/v1/recommendations e /v1/feedback"]
    flagd["flagd<br/>consulta flags.json"]
    prometheus["Prometheus<br/>scrape Actuator"]
    csv[("data/processed/test.csv")]

    subgraph api["Contêiner crm-api — Spring Boot, package by feature"]
        subgraph opp["Feature opportunity"]
            oppc["OpportunityController"]
            opps["OpportunityService<br/>regras de autorização e elegibilidade"]
            oppr["OpportunityRepository<br/>SQL de oportunidades e canais"]
            seed["OpportunityCsvImporter<br/>carga inicial idempotente"]
        end

        subgraph rec["Feature recommendation"]
            recc["RecommendationController"]
            recs["RecommendationService<br/>orquestra decisão, simulação<br/>e feedback terminal"]
            recr["RecommendationRepository<br/>histórico, evidências e feedback"]
            client["RecommendationApiClient<br/>adaptador REST do motor"]
        end

        subgraph cfg["Feature configuration"]
            cfgc["ConfigurationController<br/>API pública + flags internas"]
            cfgs["ConfigurationService<br/>invariantes, versionamento<br/>e concorrência otimista"]
            cfgr["ConfigurationRepository<br/>snapshots imutáveis"]
            factory["FlagdConfigurationFactory<br/>converte snapshot em flags"]
        end

        shared["Shared<br/>OpenAPI, CORS, Problem Details,<br/>paginação e tratamento de erros"]
        actuator["Spring Actuator<br/>health, readiness e métricas"]
    end

    web --> oppc
    web --> recc
    web --> cfgc
    oppc --> opps --> oppr --> postgres
    seed -->|lê| csv
    seed --> oppr
    recc --> recs
    recs --> opps
    recs --> recr --> postgres
    recs --> client -->|REST| motor
    cfgc --> cfgs --> cfgr --> postgres
    cfgc --> factory
    factory --> cfgs
    flagd -->|GET /internal/openfeature/flags.json| cfgc
    shared -. comportamento transversal .-> oppc
    shared -. comportamento transversal .-> recc
    shared -. comportamento transversal .-> cfgc
    prometheus -->|GET /actuator/prometheus| actuator
    actuator --> postgres
    actuator -->|readiness| motor

    classDef component fill:#e8f1fb,stroke:#0f6cbd,color:#242424;
    classDef external fill:#f5f5f5,stroke:#616161,color:#242424;
    classDef data fill:#fff4ce,stroke:#8a6914,color:#242424;
    class oppc,opps,oppr,seed,recc,recs,recr,client,cfgc,cfgs,cfgr,factory,shared,actuator component;
    class web,motor,flagd,prometheus external;
    class postgres,csv data;
```

O CRM API não decide o melhor canal. Ele protege o domínio do CRM, remove atributos que não
devem chegar ao modelo, valida o canal devolvido pelo motor e mantém uma trilha relacional da
oportunidade, da recomendação e do feedback.

## 3C. Componentes do motor `api`

```mermaid
flowchart TB
    crm["CRM API"]
    flagd["flagd / OpenFeature"]
    prometheus["Prometheus"]
    alloy["Alloy"]
    collector["OpenTelemetry Collector"]
    assets[("configs, artifacts e reports")]
    sqlite[("SQLite runtime/serving")]

    subgraph api["Contêiner api — FastAPI"]
        http["Interface HTTP + schemas<br/>recommendations, feedback,<br/>health, ready e metrics"]
        middleware["Middleware de observação<br/>latência, status e correlação"]
        service["RecommendationService<br/>elegibilidade, decisão, atribuição<br/>e idempotência"]
        runtime["RuntimeConfigurationProvider<br/>avalia flags e fallback estático"]
        policies["Policy Engine<br/>baseline fixa + Thompson Sampling<br/>segmentado"]
        loader["Artifact Loader e gates<br/>modelo, política, versões<br/>e evidências M3/M4"]
        repository["SQLiteServingRepository<br/>decisões mínimas e feedback terminal"]
        telemetry["Telemetria<br/>métricas Prometheus, logs JSONL<br/>e traces OpenTelemetry"]
    end

    crm -->|REST| http
    http --> middleware --> service
    service --> runtime
    runtime -->|avaliação gRPC| flagd
    service --> policies
    loader -->|carrega e valida| assets
    loader --> policies
    service --> repository --> sqlite
    middleware --> telemetry
    service --> telemetry
    prometheus -->|GET /metrics| http
    telemetry -->|arquivo JSONL| alloy
    telemetry -->|OTLP gRPC| collector

    classDef component fill:#e8f1fb,stroke:#0f6cbd,color:#242424;
    classDef external fill:#f5f5f5,stroke:#616161,color:#242424;
    classDef data fill:#fff4ce,stroke:#8a6914,color:#242424;
    class http,middleware,service,runtime,policies,loader,repository,telemetry component;
    class crm,flagd,prometheus,alloy,collector external;
    class assets,sqlite data;
```

A baseline aprovada é o rollback seguro. A política adaptativa só aprende quando o modo e a
configuração ativa permitem; uma simulação contrafactual não inventa recompensa. O SQLite
guarda o mínimo necessário para idempotência e aprendizagem, enquanto o PostgreSQL mantém a
visão de negócio exibida pelo CRM.

## 3D. Componentes da execução do pipeline

```mermaid
flowchart LR
    pessoa["Pessoa MLE"]
    mlflow["MLflow Tracking Server"]
    dados[("data/")]
    artefatos[("artifacts/ + reports/")]

    subgraph airflow["Contêiner airflow — mesmos módulos também empacotados nos jobs CLI"]
        dag["DAG datathon_pipeline_m1_m4<br/>dependências, retry, timeout e logs"]
        m1["M1 — translate + contracts<br/>tradução e validação"]
        m2["M2 — prepare<br/>deduplicação, proteção contra leakage<br/>e splits estratificados"]
        m3["M3 — train_propensity<br/>baseline, Dummy e Regressão Logística"]
        m4["M4 — replay<br/>baseline versus Thompson Sampling"]
        tracking["mlflow_tracking<br/>parâmetros, métricas, tags<br/>e artefatos"]
    end

    pessoa -->|Trigger manual| dag
    dag --> m1 --> m2 --> m3 --> m4
    dados --> m1
    m1 --> dados
    m2 --> dados
    m3 --> artefatos
    m4 --> artefatos
    m3 --> tracking
    m4 --> tracking
    tracking -->|HTTP| mlflow

    classDef component fill:#e8f1fb,stroke:#0f6cbd,color:#242424;
    classDef external fill:#f5f5f5,stroke:#616161,color:#242424;
    classDef data fill:#fff4ce,stroke:#8a6914,color:#242424;
    class dag,m1,m2,m3,m4,tracking component;
    class pessoa,mlflow external;
    class dados,artefatos data;
```

O Airflow somente organiza a execução. A lógica continua nos módulos de `src/`, que também
são chamados pelo `run_container_pipeline.py` nos serviços `prepare`, `train`, `evaluate` e
`pipeline`. O MLflow registra o experimento; ele não controla dependências nem agenda tarefas.

## Sequência da demonstração de negócio

1. O frontend carrega oportunidades e histórico pela CRM API.
2. A CRM API verifica autorização, bloqueio e canais elegíveis no PostgreSQL.
3. O motor consulta a configuração OpenFeature, escolhe a política e retorna a decisão com
   evidências e versões.
4. A CRM API valida e persiste a recomendação antes de apresentá-la ao operador.
5. O feedback manual ou histórico é enviado ao motor e salvo na trilha do CRM.
6. Métricas, logs e traces permitem explicar o comportamento técnico da mesma execução.

Voltar ao [C4 — Nível 1: Contexto](01-contexto.md) ou ao
[C4 — Nível 2: Contêineres](02-conteineres.md).
