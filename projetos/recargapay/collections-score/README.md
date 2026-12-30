# Collections Score

Modelo preditivo que orienta quem acionar, por qual canal e com qual estratégia de cobrança.



**Contexto:** RecargaPay

## Problema de negócio

A operação de cobrança precisava entender o comportamento dos clientes e prever a chance de pagamento para direcionar melhor suas ações.

## Desafio técnico

Transformar histórico de pagamentos, interações, uso de produtos e dados de bureaus em variáveis preditivas, e levar o score até a decisão de cobrança.

## Arquitetura

Dados → Variáveis → Modelo → Priorização → Ação

## Tecnologias

- Python
- PySpark
- SQL
- Machine learning
- KS, AUC e Gini
- Testes A/B

## Implementação

- Análise do comportamento de pagamento, canais e produtos.
- Construção de variáveis de endividamento, sazonalidade, tendência e engajamento.
- Modelagem com validação cruzada e avaliação por KS, AUC e Gini.
- Uso do score para priorizar e segmentar a carteira.
- Testes A/B para aprender quais ações e canais funcionam melhor.

## Resultados e impacto

- Priorização e segmentação da carteira orientadas por score.
- Melhor direcionamento de ações e canais.
- Aprendizado contínuo por testes A/B.

## Aprendizados

- Um score só gera valor quando muda a ação da operação.
- Testes A/B separam o efeito da estratégia do efeito do acaso.
