# Painel macroeconômico de México e Colômbia

Pipelines em Python e SQL e dashboards no Databricks para acompanhar PIB, atividade econômica e inflação dos dois países.

Projeto com estatísticas oficiais e públicas do INEGI, do Banxico e do DANE.

**Contexto:** Nubank

## Problema de negócio

O acompanhamento das economias do México e da Colômbia dependia de trabalho manual em planilhas.

## Desafio técnico

Padronizar fontes com formatos diferentes, de APIs a planilhas publicadas, e aplicar o mesmo tratamento estatístico aos dois países.

## Arquitetura

Fontes → Ingestão → Ajuste sazonal → Tabelas → Dashboards

## Tecnologias

- Databricks (notebooks, Delta, AI/BI)
- PySpark
- Python
- SQL
- X-13ARIMA-SEATS
- Genie Code

## Implementação

- Ingestão em notebooks Python no Databricks, por API e pelas planilhas oficiais publicadas.
- Lista de séries em arquivo de configuração, para incluir novas sem mudar o código.
- Ajuste sazonal com detecção automática de outliers.
- Tabelas por tema: PIB, atividade, inflação e núcleos.
- Dashboards com filtro único de frequência mensal, trimestral e anual.
- Desenvolvimento dos gráficos com apoio de IA e um modelo de prompt documentado.

## Resultados e impacto

- Entregue e em produção para os dois países.
- Trabalho manual em planilhas substituído por uma rotina repetível.
- Checklist mensal e guia de transição documentados.

## Aprendizados

- Separar a configuração do código facilita a inclusão de novas séries.
- Padronizar cores, filtros e frequências mantém os gráficos comparáveis.
