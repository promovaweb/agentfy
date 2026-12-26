---
name: agentfy-files
min_agentfy_version: 0.8.2
description: Orienta a leitura de arquivos do espaço, anexos da automação e grupos de arquivos de referência no Agentfy sem sair da pasta permitida.
---

# Arquivos, anexos e kits de referência

Use esta skill para localizar os arquivos do espaço, baixar anexos enviados na automação e consultar os kits de referência antes de produzir qualquer entrega.

## Passo a passo

1. Liste os anexos da automação e leia os arquivos relevantes.
2. Consulte os kits de referência associados ao espaço ou à automação para seguir padrões, guias e modelos da equipe.
3. Ao criar ou atualizar arquivos do espaço, respeite a pasta raiz do espaço e evite arquivos com senhas ou chaves.

## Comandos e tools disponíveis hoje

- Arquivos do espaço (CLI): `agentfy files list <space-id> --json`, `agentfy files show <space-id> <arquivo> --json`
- Anexos da automação (CLI): `agentfy attachments list <task-id> --json`, `agentfy attachments show <attachment-id> --json`, `agentfy attachments add <task-id> <arquivo> --json`
- Kits de referência (CLI): `agentfy kits list --space <space-id> --json`, `agentfy kits show <kit-id> --json`, `agentfy kits preview <task-id> --json`
- MCP: `files_list`, `files_read`, `attachments_list`, `attachments_show`, `attachments_add`, `kits_list`, `kits_show`, `tasks_prompt_preview`

Nunca apague arquivos fora do que o pedido diz explicitamente.
