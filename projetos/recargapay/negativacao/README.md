# Automação do processo de negativação

Pipeline que prepara, envia e acompanha registros nos bureaus de crédito, sem planilhas.



**Contexto:** RecargaPay

## Problema de negócio

O processo exigia cruzar arquivos em Excel, montar arquivos separados para cada bureau e acompanhar os retornos manualmente.

## Desafio técnico

Atender os formatos de dois bureaus em um só fluxo, tratar os retornos automaticamente e manter os times informados.

## Arquitetura

Bases → Pipeline → APIs → Retorno → SlackBot

## Tecnologias

- Databricks
- PySpark
- Python
- SQL
- APIs de bureaus
- SlackBot

## Implementação

- Consolidação e tratamento dos arquivos no Databricks.
- Envio automatizado pelas APIs da Boa Vista e da Serasa.
- Recebimento automático dos retornos.
- Notificação dos times de Cobrança e Crédito via SlackBot.

## Resultados e impacto

- Redução de aproximadamente 3 horas de execução manual.
- Processo padronizado, com mais controle e rastreabilidade.
- Comunicação imediata com os times e menos retrabalho.

## Aprendizados

- Automatizar o retorno é tão importante quanto automatizar o envio.
- Notificação no canal do time reduz a necessidade de acompanhamento manual.
