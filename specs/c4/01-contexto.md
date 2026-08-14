# C4 — Nível 1: Contexto do sistema

Este diagrama mostra quem usa a solução, qual problema ela resolve e quais fontes externas
alimentam a demonstração. Neste nível, a plataforma é tratada como um único sistema; os
detalhes técnicos aparecem nos níveis seguintes.

```mermaid
flowchart LR
    operador["Pessoa operadora do CRM<br/>Consulta oportunidades, solicita recomendações<br/>e informa conversão ou não conversão"]
    cientista["Pessoa cientista de dados / MLE<br/>Prepara dados, treina, compara políticas<br/>e acompanha experimentos"]
    revisora["Pessoa revisora de modelo<br/>Analisa evidências e autoriza configuração<br/>ou retorno à baseline"]
    operacao["Pessoa responsável pela operação<br/>Acompanha saúde, métricas, logs,<br/>traces e alertas"]
    fonte[("Bank Marketing<br/>Kaggle / UCI<br/>snapshot CSV histórico")]

    sistema["Plataforma local de recomendação de canal<br/><br/>Escolhe celular ou telefone para o próximo contato,<br/>registra feedback, preserva a trilha da decisão<br/>e torna o ciclo de ML observável"]

    operador -->|Opera oportunidades pelo navegador| sistema
    cientista -->|Executa o pipeline e analisa experimentos| sistema
    revisora -->|Revisa resultados e publica parâmetros controlados| sistema
    operacao -->|Monitora e diagnostica a execução| sistema
    fonte -->|Fornece dados históricos versionados; não é integração online| sistema

    classDef person fill:#e8f1fb,stroke:#0f6cbd,color:#242424,stroke-width:1.5px;
    classDef system fill:#0f6cbd,stroke:#0b4a7f,color:#ffffff,stroke-width:2px;
    classDef external fill:#f5f5f5,stroke:#616161,color:#242424,stroke-dasharray:4 3;
    class operador,cientista,revisora,operacao person;
    class sistema system;
    class fonte external;
```

## Responsabilidade da plataforma

A solução transforma um histórico público de campanhas em uma demonstração reproduzível do
ciclo completo: preparação dos dados, treinamento, avaliação de política, recomendação online,
feedback e observabilidade. O CRM é a experiência de negócio; o motor Python é responsável
pela decisão; Airflow e MLflow explicam como o processo foi executado e quais resultados foram
obtidos.

## Fronteiras e limites

- A recomendação escolhe o **próximo canal elegível**, e não um produto financeiro.
- A aplicação não efetua ligações, não envia mensagens e não integra um CRM externo.
- A base é um snapshot local. Kaggle/UCI não é consultado durante a execução.
- Uma simulação histórica só observa recompensa quando o canal recomendado coincide com o
  canal realmente registrado; os demais casos continuam com resultado desconhecido.
- A política adaptativa é demonstrativa e possui baseline fixa, kill switch e revisão humana.
- Toda a topologia descrita é local, vinculada ao loopback e executada com Podman Compose.

## Jornadas que atravessam o sistema

| Jornada | Início | Resultado |
|---|---|---|
| Operação de CRM | pessoa operadora abre uma oportunidade | recomendação e feedback ficam auditáveis |
| Experimentação | pessoa MLE executa M1–M4 | métricas, relatórios, modelos e runs no MLflow |
| Governança | pessoa revisora avalia evidências | configuração versionada ou rollback para a baseline |
| Operação técnica | pessoa responsável abre o Grafana | métricas, logs, traces e alertas correlacionados |

Próximo nível: [C4 — Nível 2: Contêineres](02-conteineres.md).

