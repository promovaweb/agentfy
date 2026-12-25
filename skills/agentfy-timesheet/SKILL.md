---
name: agentfy-timesheet
min_agentfy_version: 0.8.2
description: Orienta o registro de início, progresso e conclusão de execuções de automações para acompanhamento de tempo no Agentfy.
---

# Folha de ponto e acompanhamento de execuções

Use esta skill para manter o histórico da execução claro para quem acompanha a automação no Agentfy.

## Boas práticas durante a execução

1. Consulte o estado da automação e da execução atual antes de iniciar entregas longas.
2. Registre marcos objetivos na conversa da automação quando iniciar, pausar aguardando resposta ou finalizar uma etapa relevante.
3. Ao terminar, informe de forma resumida o que foi entregue e quais verificações passaram.

## Comandos e tools disponíveis hoje

- CLI: `agentfy automations show <task-id> --json`
- CLI: `agentfy runs list --task <task-id> --json`
- CLI: `agentfy runs show <run-id> --json`
- CLI: `agentfy automations comments add <task-id> --text "<resumo>" --json`
- MCP: `tasks_show`, `runs_list`, `runs_show`, `tasks_comments_add`

Não altere configurações do servidor nem encerre o Herdr durante o registro de andamento.
