# Credit Decision Intelligence

Motor analítico que combina dados, modelos e políticas para apoiar decisões de crédito.



**Contexto:** RecargaPay

## Problema de negócio

A decisão de crédito dependia de combinar informações comportamentais, cadastrais, financeiras e de bureaus para avaliar o risco e orientar políticas.

## Desafio técnico

Unir fontes diferentes em atributos consistentes e ligar a probabilidade de inadimplência a regras, limites e segmentos.

## Arquitetura

Fontes → Atributos → Modelos → Políticas → Saídas

## Tecnologias

- Python
- PySpark
- SQL
- Machine learning
- Feature engineering
- Credit risk
- Política de crédito

## Implementação

- Integração das fontes de comportamento, bureaus, cadastro e mercado.
- Criação e transformação de variáveis.
- Modelos estatísticos e ensembles para estimar o risco.
- Tradução do score em políticas, limites e estratégias.
- Entrega de score individual, limite sugerido, segmentos e ações preventivas.

## Resultados e impacto

- Políticas de crédito mais assertivas.
- Melhor equilíbrio entre risco e crescimento.
- Decisões mais rápidas e escaláveis.

## Aprendizados

- Modelo e política precisam ser desenhados juntos.
- Saídas simples, como limite e segmento, facilitam o uso pelo negócio.
