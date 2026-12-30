# Esteira de negativação e acompanhamento no n8n

Uma esteira para cartão de crédito, empréstimo pessoal e consignado CLT, com avisos automáticos no Slack para a diretoria.



**Contexto:** RecargaPay

## Problema de negócio

Cartão de crédito, empréstimo pessoal e consignado CLT têm ritmos diferentes, e o processo de negativação precisava acompanhar os três e manter a diretoria de Crédito e Cobrança informada.

## Desafio técnico

Conciliar dois ritmos de dados: no cartão, a base transacional do dia, atualizada de hora em hora e com grande volume; no empréstimo pessoal, o acompanhamento do cliente nos meses seguintes à contratação.

## Arquitetura

Produtos → Dados → n8n → API do Slack → Diretoria

## Tecnologias

- n8n
- API do Slack
- SlackBot
- Automação de processos
- Crédito e cobrança

## Implementação

- Criação da esteira de negativação no n8n para os três produtos.
- Uso da base transacional do dia, de hora em hora, no cartão de crédito.
- Régua de acompanhamento dos clientes de empréstimo pessoal nos meses após a contratação.
- Conexão da API do Slack ao n8n.
- Envio automático de mensagens, por bot, à diretoria de Crédito e Cobrança.

## Resultados e impacto

- Três produtos de crédito acompanhados em uma mesma esteira.
- Diretoria de Crédito e Cobrança informada automaticamente no Slack.

## Aprendizados

- Cada produto de crédito pede um ritmo próprio de acompanhamento.
- Levar o aviso ao canal que a liderança já usa facilita o acompanhamento.
