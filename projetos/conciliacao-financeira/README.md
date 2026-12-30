# Conciliação financeira multifonte com agentes

Um processo crítico, antes manual e espalhado em planilhas, virou um fluxo de ponta a ponta, recorrente e rastreável.



**Contexto:** PicPay

## Problema de negócio

A conciliação dependia de múltiplas fontes, conferências recorrentes e planilhas paralelas, com acompanhamento humano constante e risco de retrabalho.

## Desafio técnico

Transformar uma rotina artesanal em um fluxo controlado e recorrente, preservando as regras de negócio de cada etapa.

## Arquitetura

Orquestrador → Ingestão → Bandeiras → Consolidação → Publicação

## Tecnologias

- Python
- PySpark
- SQL
- Agentes de IA
- Orquestração
- ETL/ELT
- Dashboards HTML

## Implementação

- Recepção e tratamento de arquivos de múltiplas origens.
- Aplicação de regras especializadas e validações.
- Consolidação das informações em painéis HTML.
- Execução recorrente em janela controlada, com checkpoints.
- Alertas operacionais e publicação do status final.

## Resultados e impacto

- Menos execução manual e retrabalho.
- Rastreabilidade do fluxo de ponta a ponta.
- Previsibilidade na rotina diária.
- Tempo do time direcionado a análise, exceção e decisão.

## Aprendizados

- Checkpoints e alertas transformam inconsistência em sinal de ação.
- Automatizar sem perder a regra de negócio depende de etapas bem separadas.
