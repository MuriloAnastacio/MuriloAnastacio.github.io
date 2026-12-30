# Política de crédito automatizada em minutos

A política do parceiro, em PDF ou planilha, vira regras no motor de crédito, validadas por simulação e versionadas.

Nomes de parceiros e dados de clientes omitidos.

**Contexto:** Altis

## Problema de negócio

Parametrizar a política de crédito era o gargalo entre fechar um parceiro e começar a originar. Cada política virava dezenas de configurações manuais, com risco de erro em taxas e cortes.

## Desafio técnico

Traduzir um documento de negócio em regras, variáveis e parâmetros do motor, e provar que a configuração se comporta como o documento descreve.

## Arquitetura

Documento → Mapeamento → Geração → Validação → Produção

## Tecnologias

- API do motor de crédito
- SQL
- Metabase
- Bureaus de crédito
- Claude

## Implementação

- Leitura da política para extrair classes de risco, cortes, taxas, prazos, entrada, limites e documentos.
- Tradução de cada item em regra, variável ou parâmetro do motor.
- Criação de todas as políticas do parceiro de uma vez, por classe e tipo de veículo.
- Conferência política por política e simulação do comportamento das regras.
- Entrada em produção após aprovação do analista, com backup da versão anterior.

## Resultados e impacto

- Configuração de uma política completa reduzida de semanas para minutos.
- Três parceiros de segmentos diferentes colocados no ar com o mesmo método.
- Ajustes em massa aplicados e conferidos em todas as políticas do parceiro.
- Toda mudança com aprovação explícita, backup e caminho de volta.

## Aprendizados

- Tratar a política como software, com versão e teste, dá velocidade e governança.
- A automação executa e confere; a decisão continua com o analista.
