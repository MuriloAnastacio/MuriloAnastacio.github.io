# AI Operations Assistant

Assistente de IA que interpreta solicitações, classifica incidentes e integra Slack e Jira.



**Contexto:** PicPay

## Problema de negócio

Processos operacionais dependiam de acompanhamento manual e de comunicação entre diferentes times.

## Desafio técnico

Interpretar mensagens em linguagem natural, definir prioridade e responsável e manter os dois sistemas atualizados.

## Arquitetura

Slack → Agente de IA → Regras → Jira → Acompanhamento

## Tecnologias

- IA e NLP
- PySpark
- Slack
- Jira
- Automação
- Regras de negócio

## Implementação

- Recebimento de mensagens e eventos no Slack.
- Classificação do incidente e da prioridade por um agente com NLP.
- Aplicação de regras de negócio.
- Criação e atribuição de tickets no Jira.
- Notificações e atualizações até a conclusão.

## Resultados e impacto

- Menos trabalho manual no tratamento de incidentes.
- Resposta mais rápida e melhor priorização.
- Maior visibilidade para as equipes.

## Aprendizados

- IA interpreta; regras de negócio garantem previsibilidade.
- Integrar as ferramentas em uso facilita a adoção.
