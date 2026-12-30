# Integração de n8n, MySQL e Slack

Fluxo que liga o banco de dados a avisos automáticos no Slack.

Dados de clientes e parceiros omitidos.

**Contexto:** Altis

## Problema de negócio

As informações ficavam no banco de dados e precisavam chegar ao time de forma automática.

## Desafio técnico

Conectar banco de dados, automação e canal de comunicação em um único fluxo.

## Arquitetura

MySQL → n8n → API do Slack → Time

## Tecnologias

- n8n
- MySQL
- VS Code
- API do Slack
- SlackBot

## Implementação

- Preparação do ambiente no VS Code, com instalação das bibliotecas.
- Integração do n8n com o MySQL.
- Conexão da API do Slack ao n8n.
- Envio automático de mensagens pelo SlackBot.

## Resultados e impacto

- Mensagens enviadas automaticamente ao Slack.
- Banco de dados e comunicação ligados em um só fluxo.

## Aprendizados

- Separar consulta, fluxo e aviso facilita a manutenção.
- Mensagens devem levar só o necessário, sem dados pessoais.
