# Geolocalização da inadimplência

Análise geoespacial para entender diferenças regionais e apoiar a calibragem da política de crédito.



**Contexto:** RecargaPay

## Problema de negócio

Era preciso compreender como a inadimplência se distribuía pelo país e se havia padrões regionais relevantes para o crédito.

## Desafio técnico

Relacionar dados de latitude e longitude ao desempenho da carteira e transformar o resultado em informação útil para o time de Crédito.

## Arquitetura

Bases → Databricks → Análise espacial → Relatórios

## Tecnologias

- Databricks
- PySpark
- Python
- SQL
- Análise geoespacial
- Data science

## Implementação

- Uso das bases geográficas do time de Data Science no Databricks.
- Análise espacial para identificar padrões regionais.
- Geração de insights e relatórios.
- Entrega das informações ao time de Crédito.

## Resultados e impacto

- Visão regional da inadimplência.
- Identificação de padrões geográficos.
- Subsídio para calibragem das políticas de crédito.

## Aprendizados

- Localização é contexto de análise e pede cuidado para não virar critério isolado de decisão.
- O mapa ajuda a formular hipóteses, que depois precisam ser testadas.
