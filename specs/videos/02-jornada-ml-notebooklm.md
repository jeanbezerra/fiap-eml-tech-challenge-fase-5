# Roteiro para NotebookLM — Jornada de Machine Learning

## Ficha do vídeo

| Item | Direção |
|---|---|
| Título sugerido | **Do dado bruto à política candidata** |
| Subtítulo | Preparação, treinamento, replay, MLflow e Airflow no Datathon 7MLET |
| Duração | 7 a 8 minutos |
| Idioma | Português do Brasil |
| Público | banca acadêmica, pessoas de dados, engenharia e produto |
| Tom | didático, objetivo e responsável; explicar termos antes de usar siglas |
| Mensagem central | um resultado de ML só é confiável quando dados, configuração, execução, métricas e limitações podem ser reproduzidos e auditados |

## Fontes do projeto para fornecer ao NotebookLM

Use como fontes principais, nesta ordem:

1. [`README.md`](../../README.md), para a narrativa consolidada;
2. [`02_preparation.ipynb`](../../notebooks/02_preparation.ipynb), para a preparação;
3. [`03_modeling_and_baseline.ipynb`](../../notebooks/03_modeling_and_baseline.ipynb), para o treinamento;
4. [`04_policy_evaluation.ipynb`](../../notebooks/04_policy_evaluation.ipynb), para o replay;
5. [`preparation.metadata.json`](../../data/processed/preparation.metadata.json), para splits, hashes e contratos;
6. [`m3_metrics.json`](../../reports/modeling/m3_metrics.json), para as métricas dos modelos;
7. [`m4_policy_evaluation.json`](../../reports/policy/m4_policy_evaluation.json), para a política e suas limitações;
8. [`datathon_pipeline.py`](../../orchestration/dags/datathon_pipeline.py), para o DAG do Airflow;
9. [`run_container_pipeline.py`](../../scripts/run_container_pipeline.py), para a execução sem Airflow;
10. [`observability/README.md`](../../observability/README.md), para MLflow, operação e persistência local.

O NotebookLM deve se apoiar apenas nessas fontes. Se não conseguir confirmar um número ou uma
relação entre etapas, deve omiti-la em vez de preencher a lacuna por inferência.

## Regras editoriais obrigatórias

- Identificar o projeto como **Datathon 7MLET — Grupo 101**.
- Apresentar a sequência correta: **M1 → M2 → M3 → M4**.
- Não confundir o modelo de propensão com a política de decisão. A regressão logística estima
  associação com conversão; a política escolhe entre celular e telefone.
- Dizer que o pré-processamento é ajustado apenas no treino.
- Dizer que o limiar da regressão é escolhido na validação e que o teste fica reservado para a
  avaliação final.
- Não chamar Thompson Sampling de “modelo vencedor” nem de política promovida. Seu status é
  **candidata** e a baseline fixa permanece como rollback.
- Sempre apresentar a recompensa do replay junto com sua cobertura.
- Explicar que um evento só é aceito no replay quando a ação recomendada coincide com o canal
  historicamente executado; não existe recompensa contrafactual observável nos demais casos.
- Não comparar recompensa cumulativa como se as políticas tivessem a mesma cobertura.
- Diferenciar claramente: **Airflow orquestra tarefas; MLflow rastreia experimentos**.
- Informar que o Airflow standalone, o SQLite e os volumes locais atendem à demonstração
  reproduzível, não representam uma arquitetura de produção.

## Roteiro por cenas

### Cena 1 — Mais do que treinar um modelo — 0:00 a 0:35

**Narração**

> Treinar um modelo é apenas uma parte de Machine Learning Engineering. Antes de confiar em um
> resultado, precisamos responder: de onde vieram os dados? Quais transformações foram feitas?
> Onde o limiar foi escolhido? Como a política foi comparada? E seria possível executar tudo
> novamente e chegar às mesmas evidências? No Datathon 7MLET, o Grupo 101 organizou essas
> respostas em uma jornada reproduzível, do dado bruto até uma política candidata.

**Direção visual**

- Abrir com uma linha M1 → M2 → M3 → M4.
- Associar a cada marco os verbos “validar”, “preparar”, “treinar” e “avaliar”.
- Evitar iniciar pela interface do Airflow ou por código.

### Cena 2 — M1: tradução e contrato dos dados — 0:35 a 1:25

**Narração**

> O primeiro marco preserva o arquivo original e cria uma camada intermediária em português do
> Brasil. Não é apenas uma tradução de nomes. Um contrato confere quantidade de linhas e colunas,
> categorias esperadas, valores ausentes, distribuição do resultado e hash do arquivo. A fonte
> possui 41.188 registros e 21 colunas. Um identificador técnico de evento é acrescentado para
> garantir ordem estável e rastreabilidade, sem transformar esse identificador em atributo do
> modelo. Se um contrato falha, o pipeline deve parar antes de produzir qualquer modelo.

**Texto na tela**

```text
M1 — preservar → traduzir → validar → registrar evidência
```

### Cena 3 — M2: preparação sem vazamento — 1:25 a 2:35

**Narração**

> No segundo marco, 12 linhas integralmente duplicadas são removidas, restando 41.176 eventos.
> Os dados são divididos de forma estratificada e reproduzível: 70% para treino, 15% para
> validação e 15% para teste, usando a semente 42. Isso resulta em 28.823 registros de treino,
> 6.176 de validação e 6.177 de teste, todos mantendo aproximadamente 11,3% de conversões.
>
> Campos conhecidos somente depois do contato, como a duração, são bloqueados para impedir
> vazamento de informação. Atributos sensíveis de auditoria também não entram no treino. O
> pré-processador aprende medianas, escalas e categorias exclusivamente no conjunto de treino;
> depois, a mesma transformação é aplicada à validação e ao teste. Os arquivos, matrizes,
> contratos e hashes resultantes formam a linhagem da preparação.

**Direção visual**

- Mostrar os 12 duplicados saindo antes dos splits.
- Exibir três caixas: treino 70%, validação 15% e teste 15%.
- Colocar um cadeado sobre o teste até a avaliação final.
- Mostrar `duration` desviada para “auditoria”, fora do caminho de treinamento.

### Cena 4 — M3: baseline e treinamento — 2:35 a 3:50

**Narração**

> No terceiro marco, o primeiro compromisso é construir referências simples. Um classificador
> Dummy mostra o que acontece quando apenas a frequência da classe é considerada. Uma regressão
> logística estima a probabilidade de conversão a partir do contexto pré-decisão e do canal
> observado. Em paralelo, a baseline de decisão escolhe sempre o canal com melhor conversão no
> treino, que neste conjunto foi celular.
>
> O limiar da regressão, aproximadamente 0,205, é escolhido pela melhor medida F1 na validação,
> nunca no teste. Na avaliação final, a regressão alcança PR-AUC de 0,4664, ROC-AUC de 0,8129 e
> Brier score de 0,0771, com precisão de 45,37% e recall de 57,04%. Essas métricas mostram poder
> preditivo e calibração, mas não provam que o canal causa conversão. O artefato do modelo, a
> política fixa, coeficientes, previsões e métricas ficam versionados como evidência do M3.

**Direção visual**

- Colocar Dummy, Regressão Logística e baseline fixa em papéis diferentes.
- Mostrar “limiar escolhido na validação” antes de abrir o cadeado do teste.
- Não representar a regressão logística como o componente que escolhe diretamente o canal.

### Cena 5 — M4: avaliando a política por replay — 3:50 a 5:20

**Narração**

> O quarto marco compara a baseline com Thompson Sampling segmentado. A política adaptativa usa
> mês do contato e resultado da campanha anterior para formar segmentos com suporte mínimo. Ela
> não recebe warm start com recompensas históricas, evitando transformar o viés da política que
> gerou os dados em uma vantagem inicial. Segmentos esparsos usam um posterior global como
> fallback.
>
> A avaliação usa logged-action replay. Para cada evento histórico, a política recomenda celular
> ou telefone. Se a recomendação coincide com o canal realmente registrado, o evento é aceito, a
> recompensa é revelada e a política pode atualizar o braço escolhido. Se os canais diferem, o
> evento não informa o que teria acontecido e é ignorado para recompensa. O estado é reiniciado
> para cada split e cada uma das 30 sementes, e o intervalo de confiança usa bootstrap.
>
> No teste, a baseline apresenta recompensa de 15,19% nos eventos aceitos e cobertura de 63,11%.
> Thompson Sampling apresenta recompensa média de 17,94%, cobertura de 41,11% e exploração de
> 13,40%. O lift médio é de 2,75 pontos percentuais, com intervalo de confiança de 95% entre 2,53
> e 2,99 pontos. Como as coberturas diferem, recompensa cumulativa é apenas uma métrica de apoio.
> O resultado aprova o gate técnico de candidata; não demonstra efeito causal do canal.

**Direção visual**

- Animar eventos “aceito” e “resultado não observável” no replay.
- Exibir recompensa e cobertura lado a lado para cada política.
- Manter visível a frase “candidata, não causal”.

### Cena 6 — MLflow: a memória dos experimentos — 5:20 a 6:10

**Narração**

> Durante M3 e M4, o MLflow funciona como a memória dos experimentos. Cada execução registra
> parâmetros, métricas, tags, versões, gráficos, relatórios e artefatos. Assim, uma métrica deixa
> de ser apenas um número exibido no terminal e passa a estar ligada à configuração e aos arquivos
> que a produziram. No ambiente containerizado, o servidor e seus artefatos usam um volume
> persistente. Um job separado cria um snapshot consistente do banco e dos runs selecionados para
> que as evidências finais possam ser preservadas no repositório.

**Direção visual**

- Mostrar duas execuções: M3 modelagem e M4 política.
- Conectar parâmetros → métricas → artefatos → run.
- Não mostrar o MLflow disparando ou ordenando as tarefas.

### Cena 7 — Airflow: o mapa da execução — 6:10 a 7:00

**Narração**

> O Airflow apresenta o processo como um grafo: traduzir e validar, preparar splits, treinar
> baselines e avaliar a política. Ele controla dependências, timeout, uma nova tentativa em caso
> de falha, estado e logs de cada tarefa. O disparo é manual e apenas uma execução do DAG fica
> ativa por vez no ambiente demonstrativo.
>
> A lógica não foi reescrita dentro do Airflow. O DAG chama os mesmos módulos Python usados pelos
> jobs de linha de comando. Por isso, é possível executar `prepare`, `train`, `evaluate` ou o
> pipeline completo sem o orquestrador visual e produzir as mesmas categorias de evidência. O
> Airflow standalone usa LocalExecutor e SQLite porque o objetivo é uma demonstração local, não
> uma implantação de produção.

**Direção visual**

```text
Airflow: dependências, tentativas, estado e logs
MLflow: parâmetros, métricas, artefatos e histórico
Código de src/: uma única implementação das etapas
```

### Cena 8 — Encerramento: evidência reproduzível — 7:00 a 7:30

**Narração**

> A jornada termina com mais do que um modelo serializado. Ela entrega dados validados, splits
> rastreáveis, configurações congeladas, artefatos com hash, métricas ligadas a runs e uma política
> avaliada dentro dos limites do histórico disponível. Airflow mostra como o processo executou;
> MLflow mostra o que foi experimentado; e os relatórios explicam o que pode, e o que ainda não
> pode, ser concluído. Essa combinação transforma uma análise pontual em um processo de Machine
> Learning Engineering reproduzível.

**Tela final**

```text
Datathon 7MLET — Grupo 101
Preparar • Treinar • Avaliar • Rastrear • Orquestrar
```

## Prompt pronto para colar no NotebookLM

```text
Crie um Video Overview em português do Brasil, com duração aproximada de 7 a 8 minutos e o
título “Do dado bruto à política candidata”. O público inclui banca acadêmica, profissionais de
dados, engenharia e produto. Use tom didático, objetivo e responsável. Explique cada termo antes
de usar siglas e não transforme o vídeo em uma leitura de código.

Conte a história em oito partes: 1) por que treinar um modelo não basta; 2) M1, tradução e
contratos; 3) M2, deduplicação, splits e prevenção de leakage; 4) M3, Dummy, regressão logística
e baseline fixa; 5) M4, Thompson Sampling e logged-action replay; 6) MLflow como rastreamento dos
experimentos; 7) Airflow como orquestrador das tarefas; 8) encerramento sobre reprodutibilidade.

Use somente fatos presentes nas fontes e identifique o trabalho como Datathon 7MLET — Grupo 101.
Diferencie o modelo de propensão da política de canal. Informe que o pré-processamento é ajustado
somente no treino, que o limiar é escolhido na validação e que o teste fica reservado para a
avaliação final. Explique que o replay só revela recompensa quando a recomendação coincide com o
canal histórico. Sempre mostre recompensa e cobertura juntas. Apresente Thompson Sampling como
política candidata, não como vencedora ou promovida, e mantenha a baseline como rollback seguro.

Diferencie explicitamente: “Airflow organiza dependências, tentativas, estado e logs; MLflow
registra parâmetros, métricas, artefatos e histórico”. Mostre que ambos executam ou acompanham os
mesmos módulos versionados em src/, sem uma segunda implementação do pipeline. Ao apresentar os
resultados, mantenha visíveis as frases “coberturas diferentes” e “não demonstra causalidade”.
Não invente recompensas contrafactuais nem prometa prontidão para produção.
```

## Pacote para publicação no YouTube

**Título sugerido**

```text
Do dado bruto à política candidata | MLflow e Airflow no Datathon 7MLET
```

**Texto curto para a miniatura**

```text
Como o pipeline aprende?
```

**Descrição sugerida**

```text
Uma jornada reproduzível de Machine Learning Engineering: contratos de dados, preparação sem
vazamento, treino com baseline, avaliação de Thompson Sampling por replay, rastreamento no
MLflow e orquestração visual no Airflow.

Projeto acadêmico desenvolvido pelo Grupo 101 no Datathon 7MLET. A política adaptativa é uma
candidata demonstrativa, e os resultados históricos não comprovam efeito causal do canal.
```

