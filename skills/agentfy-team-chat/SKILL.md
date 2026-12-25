---
name: agentfy-team-chat
min_agentfy_version: 0.8.2
description: Orienta o uso de comentários da automação e conversas no Agentfy para manter a equipe informada sobre avanços e entregas.
---

# Conversa da equipe na automação

Use esta skill para ler comentários recentes da equipe e publicar atualizações curtas na automação em andamento.

## Quando comentar

- Ao confirmar que leu o pedido e os anexos de uma automação complexa.
- Quando encontrar um impedimento que exija retorno da equipe.
- Ao concluir o trabalho, resumindo o resultado e os arquivos criados ou ajustados.

## Comandos e tools disponíveis hoje

- CLI: `agentfy automations comments list <task-id> --json`
- CLI: `agentfy automations comments add <task-id> --text "<mensagem>" --json`
- CLI: `agentfy chats list --space <space-id> --json`
- CLI: `agentfy chats show <chat-id> --json`
- MCP: `tasks_comments_list`, `tasks_comments_add`, `chats_list`, `chats_show`

Mantenha cada comentário objetivo (limite de 8.000 caracteres) e sem dados confidenciais.
