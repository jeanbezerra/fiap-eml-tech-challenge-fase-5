# C4 — Nível 2: Contêineres

Esta visão abre a plataforma local e mostra os processos implantáveis, armazenamentos e
protocolos entre eles. O inventário corresponde ao [`compose.yaml`](../../compose.yaml),
incluindo os profiles opcionais `jobs` e `orchestration`.

```mermaid
flowchart TB
    operador["Pessoa operadora"]
    mle["Pessoa MLE / revisora"]
    ops["Pessoa de operação"]

    subgraph local["Plataforma local — rede datathon-observability"]
        subgraph experiencia["Experiência de CRM"]
            web["crm-web<br/>Angular + Nginx<br/>porta 80"]
            crm["crm-api<br/>Java + Spring Boot<br/>porta 8081"]
            postgres[("crm-postgres<br/>PostgreSQL 18.4<br/>volume crm-postgres-data")]
        end

        subgraph decisao["Decisão online"]
            api["api<br/>FastAPI + políticas<br/>porta 8000"]
            flagd["flagd<br/>OpenFeature<br/>portas 8013 / 8014"]
            serving[("runtime/serving<br/>SQLite de decisões e feedback")]
            artefatos[("configs + artifacts + reports<br/>políticas, modelo e linhagem")]
        end

        subgraph ml["Dados, treinamento e experimentos"]
            airflow["airflow<br/>DAG M1 → M2 → M3 → M4<br/>porta 8080; profile orchestration"]
            jobs["prepare / train / evaluate / pipeline<br/>jobs CLI efêmeros; profile jobs"]
            mlflow["mlflow<br/>tracking e UI<br/>porta 5000"]
            mlstore[("mlflow-data<br/>SQLite + artefatos dos runs")]
            snapshot["mlflow-snapshot<br/>job de snapshot consistente"]
            evidencias[("data + artifacts + reports<br/>evidências materializadas no checkout")]
        end

        subgraph observabilidade["Observabilidade"]
            process["process-exporter<br/>métricas do processo M1–M5"]
            prometheus["prometheus<br/>métricas e regras<br/>porta 9090"]
            alertmanager["alertmanager<br/>estado dos alertas<br/>porta 9093"]
            alloy["alloy<br/>coleta de logs"]
            loki["loki<br/>armazenamento de logs"]
            otel["otel-collector<br/>recepção e encaminhamento OTLP"]
            tempo["tempo<br/>armazenamento de traces"]
            grafana["grafana<br/>dashboards e correlação<br/>porta 3000"]
        end
    end

    operador -->|HTTP| web
    web -->|proxy /api e /actuator| crm
    crm -->|SQL / JDBC| postgres
    crm -->|REST: recomendação e feedback| api
    flagd -->|HTTP: busca flags versionadas| crm
    api -->|gRPC: avalia flags| flagd
    api -->|lê e grava| serving
    api -->|montagem somente leitura| artefatos

    mle -->|dispara e acompanha DAG| airflow
    mle -->|executa etapas por CLI| jobs
    mle -->|consulta runs| mlflow
    airflow -->|executa módulos Python e materializa| evidencias
    jobs -->|materializa| evidencias
    airflow -->|registra runs| mlflow
    jobs -->|registra runs| mlflow
    mlflow -->|persiste| mlstore
    snapshot -->|lê snapshot ativo| mlstore
    snapshot -->|publica cópia versionável| evidencias
    process -->|lê agregados somente leitura| evidencias

    prometheus -->|scrape /metrics| api
    prometheus -->|scrape /actuator/prometheus| crm
    prometheus -->|scrape| flagd
    prometheus -->|scrape| process
    prometheus -->|envia alertas| alertmanager
    api -->|JSONL em runtime/logs| alloy
    alloy -->|push| loki
    api -->|OTLP gRPC| otel
    otel -->|OTLP gRPC| tempo
    grafana -->|consulta| prometheus
    grafana -->|consulta| loki
    grafana -->|consulta| tempo
    grafana -->|consulta| alertmanager
    ops -->|HTTP| grafana

    classDef person fill:#e8f1fb,stroke:#0f6cbd,color:#242424;
    classDef application fill:#0f6cbd,stroke:#0b4a7f,color:#ffffff;
    classDef data fill:#fff4ce,stroke:#8a6914,color:#242424;
    classDef platform fill:#f5f5f5,stroke:#616161,color:#242424;
    class operador,mle,ops person;
    class web,crm,api application;
    class postgres,serving,artefatos,mlstore,evidencias data;
    class flagd,airflow,jobs,mlflow,snapshot,process,prometheus,alertmanager,alloy,loki,otel,tempo,grafana platform;
```

## Inventário completo do Compose

| Serviço | Perfil | Acesso padrão no host | Responsabilidade |
|---|---|---|---|
| `crm-web` | padrão | `127.0.0.1:80` | entrega a SPA Angular e encaminha API, Swagger e health ao backend Java |
| `crm-api` | padrão | `127.0.0.1:8081` | expõe o domínio de oportunidades, recomendações, feedback e configurações |
| `crm-postgres` | padrão | `127.0.0.1:5433` | persiste CRM, decisões, feedbacks e versões de configuração em PostgreSQL 18.4 |
| `flagd` | padrão | `127.0.0.1:8013/8014` | sincroniza flags do CRM e as oferece ao SDK OpenFeature do motor |
| `api` | padrão | `127.0.0.1:8000` | seleciona o canal elegível, registra feedback e publica telemetria |
| `mlflow` | padrão | `127.0.0.1:5000` | registra parâmetros, métricas, artefatos e histórico dos experimentos |
| `process-exporter` | padrão | somente rede, `9101` | converte evidências materializadas de M1–M5 em métricas agregadas |
| `prometheus` | padrão | `127.0.0.1:9090` | coleta séries temporais e avalia regras de alerta |
| `alertmanager` | padrão | `127.0.0.1:9093` | agrupa e apresenta alertas; o receiver local não envia mensagens externas |
| `alloy` | padrão | somente rede, `12345` | lê os logs JSONL da API e os encaminha ao Loki |
| `loki` | padrão | somente rede, `3100` | armazena e consulta logs estruturados |
| `otel-collector` | padrão | somente rede, `4317/4318` | recebe traces OTLP, aplica limites/lotes e encaminha ao Tempo |
| `tempo` | padrão | somente rede, `3200/4317` | armazena e consulta traces distribuídos |
| `grafana` | padrão | `127.0.0.1:3000` | reúne Prometheus, Loki, Tempo e Alertmanager em dashboards provisionados |
| `airflow` | `orchestration` | `127.0.0.1:8080` | apresenta e executa o DAG visual M1–M4 com dependências, retries e logs |
| `prepare` | `jobs` | efêmero, sem porta | executa M1 (tradução/contrato) e M2 (preparação/splits) |
| `train` | `jobs` | efêmero, sem porta | executa M3 (baseline e modelo de propensão) |
| `evaluate` | `jobs` | efêmero, sem porta | executa M4 (replay e comparação de políticas) |
| `pipeline` | `jobs` | efêmero, sem porta | executa `prepare`, `train` e `evaluate` em sequência |
| `mlflow-snapshot` | `jobs` | efêmero, sem porta | cria uma cópia consistente e versionável do banco e artefatos do MLflow |

## Fluxos que explicam a arquitetura

1. **Recomendação:** navegador → Nginx → CRM API → motor FastAPI → política selecionada.
2. **Feedback:** navegador → CRM API → motor; o resultado terminal é preservado tanto na
   trilha do CRM quanto no SQLite mínimo do motor.
3. **Configuração em tempo real:** CRM API publica o snapshot versionado → `flagd` sincroniza
   → SDK OpenFeature do motor avalia a configuração por oportunidade.
4. **Treinamento:** Airflow ou job CLI executa os mesmos módulos Python → materializa
   evidências → registra parâmetros, métricas e artefatos no MLflow.
5. **Diagnóstico:** Prometheus coleta métricas; Alloy/Loki tratam logs; Collector/Tempo tratam
   traces; Grafana correlaciona os sinais e Alertmanager apresenta os alertas.

## Persistência e isolamento local

- `crm-postgres-data` preserva os dados do CRM e as configurações publicadas.
- `runtime/serving` preserva o SQLite de decisão/feedback do motor e `runtime/logs` recebe os
  logs estruturados.
- `mlflow-data`, `airflow-data`, `prometheus-data`, `grafana-data`, `loki-data`, `tempo-data`,
  `alloy-data` e `alertmanager-data` mantêm o estado de cada ferramenta.
- `data/`, `artifacts/` e `reports/` são evidências materializadas no checkout e compartilhadas
  com os jobs por bind mounts controlados.
- As portas publicadas usam `127.0.0.1`; Loki, Tempo, Alloy, Collector e `process-exporter`
  permanecem acessíveis somente pela rede privada do Compose.

Próximo nível: [C4 — Nível 3: Componentes](03-componentes.md).
