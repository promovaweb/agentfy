---
name: agentfy-schedule
min_agentfy_version: 0.8.2
description: Orienta o agente ao lidar com pedidos de automações recorrentes, janelas de execução e conferência de automações no Agentfy.
---

# Agendamentos e rotinas no Agentfy

Use esta skill quando um pedido mencionar execução periódica, rotina recorrente ou janelas programadas dentro de um espaço.

## Como orientar e preparar rotinas

1. Deixe o pedido da rotina autônomo e repetível, sem depender de contexto implícito de uma conversa antiga.
2. Confirme o espaço, os arquivos de entrada e o formato de saída esperado em cada execução.
3. Registre na automação a periodicidade sugerida e qualquer pré-requisito para que a pessoa revise na tela de Calendário do Agentfy.

## Comandos e tools disponíveis hoje

- CLI: `agentfy automations list --space <space-id> --json`
- CLI: `agentfy automations show <task-id> --json`
- CLI: `agentfy automations comments add <task-id> --text "<detalhes da rotina>" --json`
- MCP: `tasks_list`, `tasks_show`, `tasks_comments_add`

Não crie crons do sistema operacional por conta própria; mantenha o agendamento controlado pelo Agentfy.
