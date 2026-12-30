# Pipeline de inflação do Brasil

Pipeline em Databricks, com cálculo em R, que coleta e valida o IPCA e os núcleos de inflação a partir de dados públicos.

Projeto com dados públicos do Banco Central e do IBGE.

**Contexto:** Nubank

## Problema de negócio

O IPCA e os núcleos de inflação eram mantidos em planilhas e scripts em R rodados à mão. O resultado ficava espalhado, sem validação automática e difícil de reproduzir.

## Desafio técnico

Levar o cálculo já existente em R para uma rotina agendada em Databricks, com dessazonalização por X-13, sem alterar a metodologia definida pelos analistas.

## Arquitetura

Fontes → Cálculo → Validação → Carga → Consumo

## Tecnologias

- Databricks (Jobs, Delta Lake, Unity Catalog)
- PySpark
- R
- SQL
- X-13ARIMA-SEATS
- APIs SGS e SIDRA

## Implementação

- Coleta das séries nas APIs públicas SGS, do Banco Central, e SIDRA, do IBGE.
- Cálculo em R, no Databricks, das médias dos núcleos e da variação de 3 meses dessazonalizada e anualizada.
- Comparação de cada série com a referência. Séries sem referência entram como provisórias.
- Gravação em formato longo com MERGE, para reprocessar sem duplicar o histórico.
- Execução agendada por Databricks Jobs, com tarefas independentes por fonte.
- Troca do cluster de ARM para x86, exigida pelo binário do X-13.

## Resultados e impacto

- Séries de inflação e núcleos reunidas em uma tabela Delta única.
- Todas as séries bateram com os números esperados na conferência de um mês de referência.
- Rotina documentada para ser operada por quem não conhece o projeto.

## Aprendizados

- Manter o cálculo como o autor o definiu e validar contra a referência evita corrigir o que já estava certo.
- A arquitetura do processador também é uma dependência do pipeline.
