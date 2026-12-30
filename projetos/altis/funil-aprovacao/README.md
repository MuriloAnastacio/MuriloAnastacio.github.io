# Funil de aprovação de crédito veicular

Projeto para dar visibilidade à jornada de crédito (Originação → Aprovação → Proposta → Conversão) e medir o impacto da política de crédito na aprovação. Mostra onde a política corta, separa o efeito da política do efeito de perfil dos clientes e simula a mudança do corte para uma classe de risco abaixo. A simulação foi validada com backtest: as regras da política foram reaplicadas sobre respostas de bureau armazenadas, com ~96% de concordância com as decisões reais do motor.

Dados anonimizados e arredondados.

**Contexto:** Altis

## Problema de negócio

A aprovação variava entre parceiros, mas não havia um funil único para separar o efeito do perfil dos clientes do efeito da política de crédito.

## Desafio técnico

O motor para na primeira regra reprovada. Para quem caiu no score, não se sabe se passaria nas regras seguintes, o que dificulta simular um novo corte.

## Arquitetura

Simulações → Funil → Diagnóstico → Backtest → Simulação

## Tecnologias

- SQL (CTEs, window functions, JSON)
- MySQL
- Metabase e API
- Motor de decisão de crédito
- Bureaus de crédito
- Claude

## Implementação

- Definição da unidade de análise: cliente, loja e mês da simulação.
- Isolamento de quem já passa no score principal, para separar política de perfil.
- Uso do histórico de alterações para datar cada mudança de regra.
- Backtest com as respostas de bureau guardadas na época.
- Estimativa das etapas não observadas a partir de uma faixa de referência.

## Resultados e impacto

- Funil único de originação, aprovação, proposta e conversão.
- Reimplementação das regras com cerca de 96% de concordância com o motor.
- Mudanças de política avaliadas antes de ir para produção.

## Aprendizados

- Reprovação não observada é dado ausente, não reprovação confirmada.
- O próximo passo é comparar o ganho de aprovação com a inadimplência por safra.
