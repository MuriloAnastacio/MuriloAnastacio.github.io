# Endividamento e comprometimento de renda das famílias

Replicação, em Python e Databricks, da metodologia do Banco Central para medir quanto da renda das famílias está comprometido com dívidas.

Este case descreve apenas a metodologia. Não contém dados de clientes nem resultados internos.

**Contexto:** Nubank

## Problema de negócio

Entender o peso das dívidas no orçamento das famílias exige um indicador individual, que mostre diferenças por faixa de renda e modalidade e possa ser comparado às estatísticas oficiais.

## Desafio técnico

Reproduzir as regras do Banco Central para população, renda e serviço da dívida, e explicar as diferenças em relação às séries oficiais.

## Arquitetura

População → Renda → Dívida → Indicadores → Comparação

## Tecnologias

- Databricks
- Python (pandas, statsmodels, matplotlib)
- PySpark
- SQL
- STL e X-13
- Estatística robusta
- Séries do SGS

## Implementação

- Processamento em larga escala no Databricks, com Spark e SQL.
- Cálculo do serviço da dívida com regras próprias para habitacional, cheque especial e rotativos.
- Renda líquida pelas tabelas de INSS e IRPF vigentes em cada mês, incluindo a mudança de isenção de 2026.
- Endividamento como saldo da dívida sobre 12 vezes a renda mensal.
- Mediana, quartis e média aparada, por faixa de renda e modalidade.
- Dessazonalização e comparação de nível e variação com as séries do Banco Central.
- Análise de sensibilidade a cortes, teto e piso de renda.

## Resultados e impacto

- A regra completa do serviço da dívida aproximou a trajetória do indicador da série oficial.
- Diferenças de nível restantes atribuídas à população e à definição de renda.
- Metodologia documentada passo a passo e reprodutível.

## Aprendizados

- Pequenas escolhas de definição mudam o nível do indicador.
- Comparar nível e variação separadamente ajuda a localizar a origem das diferenças.
