# Indicador de consumo das famílias

Pipeline em Databricks, com Python, R e SQL, que classifica transações agregadas e anonimizadas para estimar o consumo das famílias brasileiras.

Este case descreve apenas arquitetura, metodologia e governança. Não contém dados de clientes nem resultados do indicador.

**Contexto:** Nubank

## Problema de negócio

Acompanhar o consumo das famílias a partir de transações exige separar o que é consumo do que é apenas movimentação de dinheiro, em meios de pagamento com regras diferentes.

## Desafio técnico

Classificar transações com graus distintos de certeza e evitar que a mesma compra seja contada mais de uma vez entre crédito, débito, Pix e boleto, sem expor dados pessoais.

## Arquitetura

Fontes → Databricks → Classificação → Deduplicação → Cenários

## Tecnologias

- Databricks
- PySpark
- Python
- R
- SQL
- Modelagem de dados
- Qualidade e deduplicação
- Governança e LGPD

## Implementação

- Atuação como owner: apoio técnico à empresa parceira que construiu o pipeline e liderança das frentes de automação.
- Tabela padronizada no Databricks por meio de pagamento, particionada por data de referência.
- Classificação em consumo certo, consumo incerto e não consumo certo.
- Catálogo de 15 tipos de dupla contagem, com impacto por cenário e proposta de regras.
- Medição da cobertura geográfica para avaliar estudos regionais.
- Estimativa do custo de reprocessar 36 meses de histórico, com carga incremental diária.

## Resultados e impacto

- Séries agregadas de consumo em três cenários, para acompanhamento macroeconômico.
- Dupla contagem mapeada e com regras propostas.
- Documentos e endereços tratados apenas como hash, sem reversão.
- Passo a passo, pendências priorizadas e consultas de referência para a continuidade do projeto.

## Aprendizados

- Tratar a incerteza em cenários é mais transparente do que forçar uma classificação única.
- Estimar o custo antes de reprocessar o histórico ajuda a definir a estratégia de carga.
