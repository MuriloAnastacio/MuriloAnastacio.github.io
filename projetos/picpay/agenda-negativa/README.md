# Automação da agenda negativa

Geração e distribuição automáticas de uma rotina de cobrança antes feita à mão.



**Contexto:** PicPay

## Problema de negócio

A rotina era executada manualmente no Databricks, com exportação e envio de arquivos, e consumia cerca de 3 horas de trabalho.

## Desafio técnico

Automatizar da consolidação à entrega, mantendo o processo padronizado e rastreável.

## Arquitetura

Bases → Automação → SlackBot → E-mail

## Tecnologias

- Databricks
- PySpark
- Automação de dados
- SlackBot
- E-mail

## Implementação

- Preparação e consolidação das bases no Databricks.
- Automação da execução do processo.
- Distribuição e comunicação via SlackBot.
- Disparo automático de e-mails com anexos.

## Resultados e impacto

- Tempo operacional reduzido de cerca de 3 horas para 10 minutos.
- Processo padronizado, rastreável e escalável.
- Mais agilidade para o time de Cobrança, com menos falhas.

## Aprendizados

- Rotinas simples e frequentes podem trazer ganho rápido quando automatizadas.
- A entrega precisa chegar onde o time já trabalha.
