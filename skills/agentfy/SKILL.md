---
name: agentfy
min_agentfy_version: 0.8.2
description: Porta de entrada do agente no Agentfy. Explica como ler o contexto do espaço e da tarefa e qual skill do sistema consultar em cada etapa.
---

# Agentfy: guia de trabalho do agente

Esta skill é mantida pelo binário do Agentfy. Use-a ao iniciar qualquer tarefa dentro de um espaço gerenciado pelo Agentfy.

## 1. Leia o contexto antes de agir

Quando o Agentfy abre uma execução, consulte as variáveis de ambiente disponíveis na sessão (como `AGENTFY_SPACE_ID`, `AGENTFY_TASK_ID` e `AGENTFY_RUN_ID`) e confirme o pedido completo da tarefa antes de alterar arquivos.

Comandos úteis no terminal:

- `agentfy spaces show <space-id> --json`
- `agentfy tasks show <task-id> --json`
- `agentfy runs show <run-id> --json`
- `agentfy system-skills list --space <space-id> --json`

Tools equivalentes no MCP do Agentfy:

- `spaces_show`
- `tasks_show`
- `runs_show`
- `system_skills_list` e `system_skills_show`

## 2. Escolha a skill específica para cada ação

- **Arquivos, anexos e kits de referência**: consulte `agentfy-files`.
- **Conversa com a equipe na tarefa**: consulte `agentfy-team-chat`.
- **Perguntas quando faltar uma escolha da pessoa**: consulte `agentfy-questions`.
- **Entregas HTML e artefatos da tarefa**: consulte `agentfy-artifacts`.
- **Registro de tempo e andamento**: consulte `agentfy-timesheet`.
- **Tarefas recorrentes e agendamentos**: consulte `agentfy-schedule`.

## 3. Regras básicas de segurança

- Trabalhe apenas dentro da pasta do espaço da tarefa.
- Não exponha senhas, tokens ou chaves em comentários, logs ou respostas.
- Não execute operações de controle de versão remoto nem apague pastas fora do escopo pedido.
