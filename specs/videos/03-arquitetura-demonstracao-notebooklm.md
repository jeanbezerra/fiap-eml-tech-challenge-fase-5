# Roteiro para NotebookLM — Arquitetura e demonstração

## Ficha do vídeo

| Item | Direção |
|---|---|
| Título sugerido | **Da tela ao trace: uma recomendação explicada de ponta a ponta** |
| Subtítulo | Arquitetura C4, CRM, recomendação, feedback e observabilidade |
| Duração | 7 a 8 minutos |
| Idioma | Português do Brasil |
| Público | banca acadêmica, pessoas de negócio, arquitetura, desenvolvimento e operação |
| Tom | narrativo, visual e didático; explicar responsabilidades sem listar tecnologias mecanicamente |
| Mensagem central | a recomendação não é uma caixa-preta isolada: ela percorre componentes com responsabilidades claras, deixa evidências e pode ser acompanhada da interface até a telemetria |

## Fontes do projeto para fornecer ao NotebookLM

Use como fontes principais, nesta ordem:

1. [`README.md`](../../README.md), para o storytelling e o escopo;
2. [`01-contexto.md`](../c4/01-contexto.md), para o C4 de contexto;
3. [`02-conteineres.md`](../c4/02-conteineres.md), para serviços, fluxos e persistência;
4. [`03-componentes.md`](../c4/03-componentes.md), para CRM Web, CRM API, motor e pipeline;
5. [`CRM_README.md`](../../CRM_README.md), para regras, endpoints e configuração em tempo real;
6. [`observability/README.md`](../../observability/README.md), para métricas, logs, traces e alertas;
7. [`compose.yaml`](../../compose.yaml), para a topologia executável;
8. [`crm.models.ts`](../../crm-web/src/app/core/models/crm.models.ts), para os estados exibidos no CRM;
9. [`RecommendationService.java`](../../crm-api/src/main/java/br/com/fiap/_mlet/datathon/grupo101/crm/api/recommendation/RecommendationService.java), para recomendação e feedback;
10. [`main.py`](../../src/api/main.py), para os endpoints e a telemetria do motor.

O vídeo deve usar somente fatos sustentados pelas fontes. Nomes, responsabilidades e fluxos não
devem ser completados por suposição.

## Regras editoriais obrigatórias

- Identificar o projeto como **Datathon 7MLET — Grupo 101**.
- Usar os níveis C4 na ordem: **Contexto → Contêineres → Componentes**.
- Explicar que “contêiner” no C4 representa uma unidade executável ou armazenamento, enquanto
  Podman é a tecnologia que executa essa topologia local.
- Não apresentar os 20 serviços como uma lista desconectada. Agrupá-los em experiência de CRM,
  decisão online, dados/experimentos e observabilidade.
- Não mostrar o navegador acessando PostgreSQL, `flagd` ou FastAPI diretamente. O caminho da
  operação é CRM Web → CRM API → motor de recomendação.
- Dizer que a CRM API valida regras de negócio e que o motor FastAPI escolhe a política e o canal.
- Não dizer que a regressão logística escolhe diretamente o canal.
- Explicar que feedback manual e simulação histórica têm origens diferentes.
- Não interpretar “simulação inconclusiva” como erro ou não conversão. Significa que não existe
  resultado factual para um canal diferente do historicamente executado.
- Não dizer que toda recompensa atualiza a política. O aprendizado depende da configuração ativa
  e da validade do feedback.
- Diferenciar os sinais: Prometheus recebe métricas, Loki armazena logs, Tempo armazena traces,
  Alertmanager trata alertas e Grafana consulta e correlaciona as fontes.
- Não dizer que MLflow orquestra o pipeline. Airflow organiza as tarefas; MLflow acompanha os
  experimentos.
- Informar que a arquitetura é local, containerizada, vinculada ao loopback e adequada à
  demonstração; não apresentá-la como topologia de produção.

## Roteiro por cenas

### Cena 1 — Uma recomendação é uma jornada — 0:00 a 0:35

**Narração**

> Quando uma tela recomenda “Celular”, o que aconteceu antes dessa palavra aparecer? Quais regras
> foram verificadas? Qual política tomou a decisão? Onde o resultado será salvo? E, se algo falhar,
> como descobrir em qual etapa? No Datathon 7MLET, o Grupo 101 tratou a recomendação como uma
> jornada completa: começa em uma oportunidade do CRM, atravessa um motor de decisão, recebe
> feedback e deixa sinais que podem ser acompanhados de ponta a ponta.

**Direção visual**

- Começar na tela do CRM com uma oportunidade e a recomendação “Celular”.
- Afastar a câmera e revelar que existem componentes por trás da tela.
- Exibir o título “Da tela ao trace”.

### Cena 2 — C4 nível 1: quem usa e por quê — 0:35 a 1:15

**Narração**

> O primeiro nível do modelo C4 mostra o contexto, sem começar por tecnologia. A pessoa operadora
> consulta oportunidades, solicita recomendações e informa conversões. A pessoa de Machine
> Learning prepara dados e compara políticas. Uma pessoa revisora analisa evidências antes de
> publicar configurações, enquanto a operação acompanha a saúde do sistema. A fonte é um snapshot
> histórico da base pública Bank Marketing; não existe integração online com Kaggle ou UCI.
>
> Dentro dessa fronteira, a plataforma resolve uma decisão específica: recomendar celular ou
> telefone como próximo canal elegível. Ela não escolhe produto financeiro e não realiza o contato.

**Direção visual**

- Reproduzir a lógica do C4 de contexto: pessoas ao redor de um único sistema.
- Mostrar a base histórica como fonte estática, não como serviço online.

### Cena 3 — C4 nível 2: os contêineres e seus papéis — 1:15 a 2:30

**Narração**

> No segundo nível, a plataforma se abre em contêineres. A experiência de CRM reúne o frontend
> Angular servido por Nginx, a API Java em Spring Boot e o PostgreSQL. A decisão online fica no
> motor FastAPI, apoiado por artefatos versionados, um SQLite mínimo de serving e o `flagd`, que
> oferece configurações OpenFeature.
>
> A jornada de dados possui jobs reproduzíveis, Airflow para a visão orquestrada e MLflow para o
> histórico dos experimentos. A observabilidade combina Prometheus, Alertmanager, Alloy, Loki,
> OpenTelemetry Collector, Tempo e Grafana. Ao todo, o Compose declara 20 serviços, incluindo
> jobs efêmeros e o Airflow opcional, mas eles formam quatro responsabilidades coerentes:
> experiência, decisão, experimentação e operação.
>
> Tudo roda localmente com Podman Compose. As interfaces publicadas usam o endereço de loopback;
> armazenamentos e serviços internos permanecem protegidos pela rede privada da composição.

**Direção visual**

- Construir quatro blocos, em vez de mostrar 20 caixas ao mesmo tempo.
- Usar cores consistentes para aplicação, dados e ferramentas de plataforma.
- Destacar CRM Web, CRM API e motor como o caminho principal da demonstração.

### Cena 4 — C4 nível 3: do navegador ao motor — 2:30 a 3:45

**Narração**

> O terceiro nível abre os componentes próprios. No CRM Web, o Nginx entrega a aplicação e atua
> como proxy. O App Shell organiza as rotas; a feature de oportunidades cuida da operação; a
> feature de configurações controla experimentos e rollback; e um cliente HTTP tipado concentra
> a comunicação com o backend.
>
> Na CRM API, o código é organizado por feature. O módulo de oportunidades protege autorização,
> bloqueio de contato e canais elegíveis. O módulo de recomendações coordena a decisão, o histórico
> e o feedback. O módulo de configuração mantém versões imutáveis e publica as flags internas. Os
> repositórios usam SQL explícito no PostgreSQL, e um cliente REST isolado conversa com o motor.
>
> No FastAPI, a interface HTTP encaminha a solicitação ao serviço de recomendação. Ele consulta a
> configuração em tempo real, valida elegibilidade, carrega os artefatos aprovados, seleciona a
> baseline fixa ou Thompson Sampling e persiste o mínimo necessário para idempotência e feedback.

**Direção visual**

```text
Navegador → Nginx/Angular → CRM API → FastAPI → política
                         ↘ PostgreSQL   ↘ SQLite de serving
```

### Cena 5 — A recomendação e a configuração em tempo real — 3:45 a 4:45

**Narração**

> Quando a pessoa operadora pede uma recomendação, a CRM API recupera somente o contexto necessário
> da oportunidade e confirma se existe autorização e pelo menos um canal elegível. O canal e a
> recompensa históricos ficam protegidos e não são enviados como resposta pronta ao motor.
>
> As configurações ativas são snapshots versionados no PostgreSQL. O `flagd` consulta um endpoint
> interno da CRM API e sincroniza as flags a cada poucos segundos. Pelo SDK OpenFeature, o motor
> avalia modo da política, percentual de tráfego, aprendizado e kill switch para uma chave estável
> da oportunidade. A decisão retorna canal, política, modelo, exploração, fallback e evidências.
> Antes de salvar, a CRM API ainda confirma que o canal devolvido estava elegível.

**Direção visual**

- Mostrar um snapshot `versão N` seguindo CRM API → flagd → FastAPI.
- Exibir a baseline como caminho seguro acionado pelo kill switch.
- Mostrar a decisão chegando com um “envelope de evidências”, não apenas com o canal.

### Cena 6 — Feedback sem inventar o contrafactual — 4:45 a 5:50

**Narração**

> Depois da abordagem, o operador informa “Converteu” ou “Não converteu”. Esse feedback manual é
> terminal e idempotente: a mesma recomendação não pode receber resultados conflitantes. O motor
> verifica a janela de atribuição e a configuração ativa antes de decidir se o aprendizado será
> aplicado. A CRM API preserva o resultado junto ao histórico exibido na oportunidade.
>
> A demonstração também permite simular o histórico. Se o canal recomendado é igual ao canal que
> realmente foi utilizado, existe uma recompensa observável e o registro aparece como simulado.
> Se os canais são diferentes, o estado é “Resultado ainda desconhecido”. Isso não significa erro
> nem não conversão: significa que ninguém observou o que teria acontecido naquele outro canal.
>
> Por isso, o histórico distingue explicitamente “Operador · Converteu”, “Operador · Não
> converteu”, resultados simulados e oportunidades ainda sem feedback.

**Direção visual**

- Mostrar dois caminhos: feedback fornecido pelo operador e simulação histórica.
- No caminho contrafactual, usar um ponto de interrogação e a expressão “não observado”.
- Não usar vermelho ou símbolo de falha para uma simulação inconclusiva.

### Cena 7 — Observabilidade: métricas, logs, traces e alertas — 5:50 a 7:05

**Narração**

> A mesma recomendação produz sinais operacionais. A API publica métricas de tráfego, latência,
> erros, política, exploração, fallback e feedback. O Prometheus coleta essas métricas, além da
> saúde da CRM API, do `flagd` e das evidências agregadas do pipeline. Suas regras enviam estados
> de alerta ao Alertmanager.
>
> Os logs estruturados da API são gravados em JSON. O Alloy lê esses arquivos e os envia ao Loki.
> Os traces seguem pelo protocolo OpenTelemetry até o Collector, que os encaminha ao Tempo. O
> Grafana não substitui essas ferramentas: ele consulta Prometheus, Loki, Tempo e Alertmanager e
> reúne os sinais em dashboards. Um identificador de trace permite sair de um log e chegar à
> execução correspondente sem registrar o corpo completo da requisição.
>
> Para o processo de ML, o `process-exporter` transforma evidências de M1 a M5 em métricas. O
> Airflow mostra dependências e logs das tarefas, enquanto o MLflow mantém parâmetros, métricas e
> artefatos dos experimentos. Cada ferramenta responde a uma pergunta diferente.

**Direção visual**

```text
Métricas → Prometheus → Alertmanager
Logs     → Alloy → Loki
Traces   → OTel Collector → Tempo
                       Grafana consulta e correlaciona
```

### Cena 8 — Encerramento: explicar, operar e aprender — 7:05 a 7:35

**Narração**

> A arquitetura local foi desenhada para contar a história completa de uma decisão. O C4 mostra
> quem participa, quais processos executam a solução e como o código é dividido. O CRM transforma
> a política em uma experiência operacional. O feedback fecha o ciclo sem inventar resultados, e
> a observabilidade torna falhas e comportamentos investigáveis. É uma topologia de demonstração
> reproduzível, não uma implantação de produção, mas já estabelece separação de responsabilidades,
> persistência, rollback e evidências para evoluir com segurança.

**Tela final**

```text
Datathon 7MLET — Grupo 101
Contexto → Contêineres → Componentes
Recomendação → Feedback → Evidência
```

## Prompt pronto para colar no NotebookLM

```text
Crie um Video Overview em português do Brasil, com duração aproximada de 7 a 8 minutos e o título
“Da tela ao trace: uma recomendação explicada de ponta a ponta”. O público inclui banca acadêmica,
pessoas de negócio, arquitetura, desenvolvimento e operação. Use tom narrativo, visual e didático.
Explique responsabilidades e jornadas; não transforme o vídeo em uma lista de tecnologias.

Organize o vídeo em oito partes: 1) uma recomendação como jornada; 2) C4 nível 1, contexto e
pessoas; 3) C4 nível 2, contêineres agrupados em experiência, decisão, experimentação e operação;
4) C4 nível 3, componentes do CRM Web, CRM API e FastAPI; 5) recomendação e OpenFeature/flagd;
6) feedback manual, simulação factual e resultado contrafactual desconhecido; 7) métricas, logs,
traces e alertas; 8) conclusão sobre explicabilidade e operação.

Use somente fatos presentes nas fontes e identifique o projeto como Datathon 7MLET — Grupo 101.
Mostre o caminho Navegador → CRM Web → CRM API → FastAPI. Não mostre o navegador acessando banco,
flagd ou motor diretamente. Explique que a CRM API protege as regras de negócio e que o FastAPI
escolhe a política e o canal. Não diga que a regressão logística escolhe diretamente o canal.

Explique que “simulação inconclusiva” significa ausência de recompensa factual observável, não
erro ou não conversão. Diferencie feedback manual e histórico e não afirme que todo feedback gera
aprendizado. Diferencie também: Prometheus para métricas, Loki para logs, Tempo para traces,
Alertmanager para alertas e Grafana para consulta e correlação. Airflow orquestra tarefas; MLflow
rastreia experimentos. Informe que os 20 serviços compõem uma topologia local de demonstração em
Podman Compose, não uma arquitetura de produção.

Use os diagramas C4 como base visual, simplificando-os progressivamente. Termine com a sequência
“Contexto → Contêineres → Componentes” e “Recomendação → Feedback → Evidência”.
```

## Pacote para publicação no YouTube

**Título sugerido**

```text
Da tela ao trace | Arquitetura C4 e observabilidade no Datathon 7MLET
```

**Texto curto para a miniatura**

```text
O que acontece após o clique?
```

**Descrição sugerida**

```text
Conheça a arquitetura completa da demonstração do Grupo 101: C4, CRM Angular e Java, motor de
recomendação FastAPI, feedback auditável, OpenFeature e uma stack open source de observabilidade
com Prometheus, Grafana, Loki, Tempo, Alloy, OpenTelemetry e Alertmanager.

O projeto é acadêmico, roda localmente com Podman Compose e recomenda o próximo canal elegível
entre celular e telefone. Resultados históricos não representam evidência causal.
```

