# Recuperação de clientes de alta renda

Revisão de restrições históricas de crédito para retomar, com responsabilidade, o relacionamento com bons clientes.



**Contexto:** Santander

## Problema de negócio

Clientes de alta renda seguiam sem acesso a crédito por causa de uma marcação histórica de inadimplência. O banco deixava de atender um público que poderia ter hoje um perfil de risco diferente.

## Desafio técnico

Demonstrar com dados se a restrição ainda refletia o risco atual, combinando comportamento histórico, movimentação e informações externas, antes de propor qualquer mudança.

## Arquitetura

Base histórica → Backtest → Bureaus e mercado → Decisão → Monitoramento

## Tecnologias

- SAS
- Power BI
- Análise de crédito
- Backtesting
- Bureaus de crédito
- Credit risk analytics

## Implementação

- Backtest da base para analisar comportamento e performance.
- Identificação de clientes de alta renda com boa movimentação.
- Consulta a bureaus e informações de mercado para validar o risco atual.
- Apresentação da hipótese e das evidências às lideranças de Risco de Crédito.
- Retirada da restrição após aprovação, com monitoramento e reavaliação de risco.

## Resultados e impacto

- Mais de R$ 1 milhão em transações após a retomada da carteira.
- Clientes voltaram a movimentar contas e produtos.
- Concessão de mais limite com segurança.

## Aprendizados

- Revisar regras continuamente revela oportunidades reais de negócio.
- Mudança em política de crédito precisa de evidência, aprovação e monitoramento.
