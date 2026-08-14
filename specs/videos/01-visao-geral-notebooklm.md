# Roteiro para NotebookLM — Visão geral do desafio

## Ficha do vídeo

| Item | Direção |
|---|---|
| Título sugerido | **Do histórico à próxima melhor conversa** |
| Subtítulo | Como dados, experimentação e feedback ajudam a escolher o próximo canal de contato |
| Duração | 6 a 7 minutos |
| Idioma | Português do Brasil |
| Público | banca acadêmica, pessoas de negócio e profissionais de tecnologia |
| Tom | claro, humano, responsável e confiante; evitar linguagem publicitária |
| Mensagem central | a solução não escolhe produtos nem prevê o futuro: ela recomenda o próximo canal elegível, aprende com feedback e preserva as evidências da decisão |

## Fontes do projeto para fornecer ao NotebookLM

Use como fontes principais, nesta ordem:

1. [`README.md`](../../README.md), para a narrativa e os resultados consolidados;
2. [`fiap-postech-mlet-datathon.pdf`](../fiap-postech-mlet-datathon.pdf), para o desafio original;
3. [`01-contexto.md`](../c4/01-contexto.md), para pessoas, problema e limites;
4. [`02-conteineres.md`](../c4/02-conteineres.md), para a visão da solução;
5. [`m3_metrics.json`](../../reports/modeling/m3_metrics.json), para as métricas preditivas;
6. [`m4_policy_evaluation.json`](../../reports/policy/m4_policy_evaluation.json), para a comparação das políticas;
7. [`CRM_README.md`](../../CRM_README.md), para o funcionamento da demonstração.

O vídeo deve usar apenas informações sustentadas por essas fontes. Quando uma informação não
estiver documentada, deve ser omitida em vez de completada por suposição.

## Regras editoriais obrigatórias

- Identificar o trabalho como **Datathon 7MLET — Grupo 101**.
- Explicar que a decisão é entre **celular** e **telefone**.
- Dizer que o sistema recomenda o **próximo canal de contato**, não um produto financeiro.
- Não tratar os registros da base como clientes identificáveis ou atuais; são dados públicos,
  históricos e sem identificadores diretos usados em uma demonstração acadêmica.
- Não afirmar que trocar o canal causa conversão. O estudo encontra associação histórica e
  avalia a política por replay observacional.
- Explicar “exploração” como testar alternativas de forma controlada para aprender, sem sugerir
  ações indiscriminadas sobre clientes.
- Não apresentar Thompson Sampling como política promovida definitivamente. Ela é uma candidata
  demonstrativa e a baseline fixa permanece como rollback seguro.
- Mencionar que `duration` foi excluída do modelo porque só é conhecida depois do contato e
  provocaria vazamento de informação.
- Não dizer que MLflow orquestra o processo: Airflow organiza a execução; MLflow registra os
  experimentos e seus resultados.
- Evitar imagens de pessoas sendo classificadas, aprovadas ou recusadas. Preferir fluxos de
  canais, dados, experimentos, dashboards e decisões auditáveis.

## Roteiro por cenas

### Cena 1 — A pergunta de negócio — 0:00 a 0:35

**Narração**

> Toda campanha começa com uma pergunta aparentemente simples: qual é a melhor forma de iniciar
> a próxima conversa? Celular ou telefone? Repetir sempre o mesmo canal é fácil, mas pode
> desperdiçar oportunidades e não cria aprendizado. O Grupo 101 transformou essa pergunta em
> um ciclo completo de Machine Learning Engineering, no qual cada recomendação pode ser
> explicada, acompanhada e melhorada com feedback.

**Direção visual**

- Começar com dois caminhos, “Celular” e “Telefone”, partindo de uma oportunidade de contato.
- Exibir o título “Do histórico à próxima melhor conversa”.
- Evitar começar com código ou arquitetura.

### Cena 2 — O problema que decidimos resolver — 0:35 a 1:20

**Narração**

> O objetivo não é escolher um produto financeiro e muito menos automatizar uma ligação. A
> decisão tem um escopo menor e mais honesto: recomendar o próximo canal que esteja autorizado
> e elegível para uma oportunidade. Uma conversão vale um; uma não conversão vale zero. Como
> referência, existe uma regra simples que usa sempre o canal com melhor conversão no conjunto
> de treino. A partir dela, avaliamos se uma política adaptativa consegue aprender com contextos
> e resultados sem perder a possibilidade de voltar para uma opção segura.

**Texto na tela**

```text
Decisão: próximo canal elegível
Opções: celular ou telefone
Feedback: converteu ou não converteu
```

### Cena 3 — Os dados e os cuidados necessários — 1:20 a 2:30

**Narração**

> O ponto de partida é a base pública Bank Marketing, publicada no Kaggle e referenciada no UCI
> Machine Learning Repository. O snapshot utilizado contém 41.188 registros e 21 colunas. A
> conversão positiva representa aproximadamente 11,3% dos casos, o que exige métricas adequadas
> para um evento menos frequente. A exploração também encontrou 12 linhas totalmente duplicadas
> e valores “unknown” que representam ausência de informação e, por isso, foram preservados.
>
> O cuidado mais importante foi com a coluna “duration”. Ela informa a duração da conversa, mas
> só existe depois que o contato já aconteceu. Usá-la para decidir o canal antes da conversa
> seria olhar para o futuro. Por isso, essa coluna permanece apenas para auditoria e não entra no
> modelo nem na política. As transformações são ajustadas somente no treino e os dados são
> separados de forma estratificada entre treino, validação e teste.

**Direção visual**

- Mostrar cartões com `41.188 registros`, `21 colunas`, `11,3% de conversão` e `12 duplicatas`.
- Animar `duration` saindo do caminho do modelo e permanecendo em uma trilha de auditoria.
- Representar `unknown` como “informação ausente preservada”, e não como erro.

### Cena 4 — Da base bruta à política candidata — 2:30 a 3:45

**Narração**

> O processo foi organizado em marcos. Primeiro, os dados são traduzidos e validados sem alterar
> a fonte bruta. Depois, duplicatas são tratadas, vazamentos são bloqueados e os conjuntos de
> treino, validação e teste são preparados. Na modelagem, uma regressão logística estima
> propensão e ajuda a avaliar a qualidade preditiva. Para a decisão de canal, a baseline fixa é
> comparada com Thompson Sampling segmentado, uma política que equilibra duas necessidades:
> aproveitar o que já funcionou e explorar alternativas de maneira controlada para aprender.
>
> O Airflow apresenta a sequência das etapas, suas dependências, tentativas e logs. O MLflow
> registra parâmetros, métricas, versões e artefatos. Assim, executar o processo e analisar um
> experimento são responsabilidades conectadas, mas diferentes.

**Direção visual**

```text
Dados brutos → preparação → modelagem → avaliação da política
                    Airflow organiza | MLflow registra
```

### Cena 5 — A proposta funcionando no CRM — 3:45 a 5:05

**Narração**

> Para aproximar o experimento de uma situação real, a solução inclui um simulador de CRM. A
> pessoa operadora consulta uma oportunidade, confirma autorização e canais elegíveis e solicita
> uma recomendação. A interface Angular conversa com uma API Java, que protege as regras do CRM
> e persiste a trilha no PostgreSQL. Essa API chama o motor de recomendação em FastAPI, que
> seleciona a política ativa e devolve o canal acompanhado das versões e evidências da decisão.
>
> Depois do contato, o operador pode informar “converteu” ou “não converteu”. Também existe uma
> simulação com o histórico. Quando o canal recomendado é igual ao canal realmente observado, o
> resultado histórico pode ser usado como feedback. Quando os canais são diferentes, a resposta
> é “resultado ainda desconhecido”: a solução não inventa o que teria acontecido. Configurações
> como tráfego adaptativo, aprendizado e kill switch podem ser publicadas de forma versionada
> com OpenFeature, mantendo a baseline como retorno seguro.

**Direção visual**

- Mostrar a sequência oportunidade → recomendação → feedback → histórico.
- Destacar os estados “Operador · Converteu”, “Operador · Não converteu”, “Simulado” e
  “Resultado ainda desconhecido”.
- Mostrar configuração versionada e rollback, sem aprofundar detalhes de implementação.

### Cena 6 — O que os resultados significam — 5:05 a 6:05

**Narração**

> No teste, a regressão logística alcançou ROC-AUC de 0,8129, PR-AUC de 0,4664 e Brier score de
> 0,0771. Na avaliação por replay, a política Thompson Sampling apresentou taxa média de
> recompensa de 17,94% nos eventos aceitos, contra 15,19% da baseline histórica: um lift médio
> de 2,75 pontos percentuais, ou 18,13% em termos relativos.
>
> Existe, porém, uma ressalva essencial. O replay só observa recompensa quando o canal escolhido
> pela política coincide com o canal registrado no histórico. A cobertura foi diferente entre
> as políticas: 41,11% para Thompson Sampling e 63,11% para a baseline. Portanto, esse resultado
> sustenta uma política candidata para experimentação; ele não prova que a troca de canal causou
> a conversão.

**Direção visual**

- Apresentar as métricas em cartões simples.
- Manter “política candidata” e “não demonstra causalidade” visíveis junto ao resultado.
- Não usar uma animação de troféu ou a expressão “modelo vencedor”.

### Cena 7 — Encerramento — 6:05 a 6:35

**Narração**

> A principal entrega não é apenas um modelo. É uma forma responsável de transformar dados em
> uma recomendação operacional: com escopo claro, baseline segura, feedback auditável,
> configuração controlada e observabilidade do dado à API. O próximo passo, antes de qualquer
> uso real, seria conduzir um experimento prospectivo com consentimento, proteção de dados e
> critérios de negócio definidos. Até lá, a solução demonstra como aprender sem esconder aquilo
> que os dados ainda não conseguem responder.

**Tela final**

```text
Datathon 7MLET — Grupo 101
Do histórico à próxima melhor conversa
Dados • Decisão • Feedback • Evidência
```

## Prompt pronto para colar no NotebookLM

```text
Crie um Video Overview em português do Brasil, com duração aproximada de 6 a 7 minutos,
intitulado “Do histórico à próxima melhor conversa”. O público é formado pela banca acadêmica,
pessoas de negócio e profissionais de tecnologia. Use tom claro, humano, responsável e
confiante, sem linguagem publicitária e sem transformar o vídeo em uma leitura de código.

Conte a história em sete partes: 1) a escolha entre celular e telefone; 2) o escopo do problema
de negócio; 3) a base Bank Marketing e os cuidados de qualidade e leakage; 4) o pipeline,
a baseline e Thompson Sampling; 5) o funcionamento da recomendação e do feedback no CRM;
6) os principais resultados com suas limitações; 7) a conclusão responsável.

Use somente fatos presentes nas fontes. Identifique o projeto como Datathon 7MLET — Grupo 101.
Deixe explícito que a solução recomenda o próximo canal elegível, não um produto financeiro;
que celular e telefone são as duas alternativas; que duration foi excluída por vazamento; e
que associação histórica não prova causalidade. Apresente Thompson Sampling como política
candidata demonstrativa e a baseline fixa como rollback seguro. Diferencie Airflow, que
organiza a execução, de MLflow, que registra experimentos. Não invente resultados para cenários
contrafactuais e não use imagens de pessoas sendo aprovadas, recusadas ou classificadas.

Use diagramas simples, cartões de métricas e a jornada oportunidade → recomendação → feedback.
Ao apresentar os resultados do replay, mostre também a diferença de cobertura e a frase
“política candidata; não demonstra causalidade”. Termine com a mensagem: “aprender sem esconder
aquilo que os dados ainda não conseguem responder”.
```

## Pacote para publicação no YouTube

**Título sugerido**

```text
Do histórico à próxima melhor conversa | Datathon 7MLET — Grupo 101
```

**Texto curto para a miniatura**

```text
Qual é o próximo melhor canal?
```

**Descrição sugerida**

```text
Como escolher entre celular e telefone de forma auditável e responsável? Neste vídeo,
apresentamos o problema de negócio, os dados Bank Marketing e a solução desenvolvida pelo
Grupo 101 no Datathon 7MLET: preparação sem vazamento, baseline segura, Thompson Sampling,
API de recomendação, feedback, MLflow, Airflow e observabilidade.

O projeto é acadêmico, usa dados públicos sem identificadores diretos e não demonstra efeito
causal do canal sobre a conversão.
```

