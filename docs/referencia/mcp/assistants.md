# MCP: `assistants`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **35**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `assistants_agents_add` | HTTP (`tasks:write`) e stdio | Add an agent to an assistant, at the end or in a position. |
| `assistants_agents_list` | HTTP (`tasks:read`) e stdio | List the agents of an assistant, in order of priority. The first rules when two files disagree. skipReason tells who is left out now. |
| `assistants_agents_move` | HTTP (`tasks:write`) e stdio | Move an agent of an assistant to another position of the list. |
| `assistants_agents_remove` | HTTP (`tasks:write`) e stdio | Take an agent out of an assistant. The agent itself is not deleted. |
| `assistants_agents_set` | HTTP (`tasks:write`) e stdio | Replace the whole list of agents of an assistant, in order of priority. |
| `assistants_archive` | HTTP (`tasks:write`) e stdio | Archive an assistant and its conversation. |
| `assistants_checks_create` | HTTP (`tasks:write`) e stdio | Add a verification check to an assistant (can_act is refused via MCP). |
| `assistants_checks_delete` | HTTP (`tasks:write`) e stdio | Delete a verification check from an assistant. |
| `assistants_checks_list` | HTTP (`tasks:read`) e stdio | List ordered verification checks of an assistant. |
| `assistants_checks_update` | HTTP (`tasks:write`) e stdio | Update a verification check (can_act cannot be enabled via MCP). |
| `assistants_create` | HTTP (`tasks:write`) e stdio | Create a proactive assistant in a space with its folder, memoria.md and endless conversation. |
| `assistants_delete` | HTTP (`tasks:write`) e stdio | Delete an assistant and its conversation. |
| `assistants_follow` | HTTP (`tasks:write`) e stdio | Follow an assistant to receive its notifications. |
| `assistants_followers_list` | HTTP (`tasks:read`) e stdio | List followers who receive notifications for an assistant. |
| `assistants_list` | HTTP (`tasks:read`) e stdio | List proactive assistants visible to the user. |
| `assistants_memory_restore` | HTTP (`tasks:write`) e stdio | Restore a previous version of memoria.md. |
| `assistants_memory_show` | HTTP (`tasks:read`) e stdio | Read the current memoria.md of an assistant. |
| `assistants_memory_update` | HTTP (`tasks:write`) e stdio | Update memoria.md of an assistant using optimistic version control. |
| `assistants_memory_versions` | HTTP (`tasks:read`) e stdio | List saved historical versions of memoria.md. |
| `assistants_pause` | HTTP (`tasks:write`) e stdio | Pause periodic checks for an assistant, optionally stopping a running round. |
| `assistants_prompt_preview` | HTTP (`tasks:read`) e stdio | Return the prompt context of an assistant, including chosen knowledge, always-read items, automatic suggestions and linked media. |
| `assistants_purge` | HTTP (`tasks:write`) e stdio | Preview (dryRun=true) or execute cleanup of old assistant runs, messages, attachments, and memory versions while preserving protected items. |
| `assistants_recreate_folder` | HTTP (`tasks:write`) e stdio | Recreate a missing assistant folder and restore memoria.md. |
| `assistants_report` | HTTP (`tasks:write`) e stdio | Report the outcome, news, external actions and usage of a verification round. |
| `assistants_resume` | HTTP (`tasks:write`) e stdio | Resume periodic checks for a paused assistant. |
| `assistants_retention_set` | HTTP (`tasks:write`) e stdio | Update global or per-assistant history retention in days (0 = never purge, >= 1 = days, or null to inherit global default for an assistant). |
| `assistants_retention_show` | HTTP (`tasks:read`) e stdio | Show global or per-assistant history retention settings, disk footprint, first-time notice state, and recent purge logs. |
| `assistants_run_now` | HTTP (`tasks:write`) e stdio | Trigger a verification round immediately. |
| `assistants_runs` | HTTP (`tasks:read`) e stdio | List recent verification rounds of an assistant. |
| `assistants_send` | HTTP (`tasks:write`) e stdio | Send a message to an assistant in its endless conversation. |
| `assistants_show` | HTTP (`tasks:read`) e stdio | Show details of an assistant including checks, runs, memory and conversation. |
| `assistants_stop` | HTTP (`tasks:write`) e stdio | Stop the currently running verification round of an assistant without pausing it. |
| `assistants_unarchive` | HTTP (`tasks:write`) e stdio | Restore an archived assistant in paused state. |
| `assistants_unfollow` | HTTP (`tasks:write`) e stdio | Stop following an assistant's notifications. |
| `assistants_update` | HTTP (`tasks:write`) e stdio | Update an assistant's name, description, icon or interval. |

## `assistants_agents_add`

Add an agent to an assistant, at the end or in a position.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agentId` | `string` | sim | - | - | agent id or handle |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |
| `position` | `null \| integer` | não | - | - | position from 1; the last when omitted |

## `assistants_agents_list`

List the agents of an assistant, in order of priority. The first rules when two files disagree. skipReason tells who is left out now.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_agents_move`

Move an agent of an assistant to another position of the list.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agentId` | `string` | sim | - | - | agent id or handle |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |
| `position` | `integer` | sim | - | - | new position from 1 |

## `assistants_agents_remove`

Take an agent out of an assistant. The agent itself is not deleted.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agentId` | `string` | sim | - | - | agent id or handle |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_agents_set`

Replace the whole list of agents of an assistant, in order of priority.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agentIds` | `null \| array<string>` | sim | - | - | agents by id or handle, in order of priority, at most 5; an empty list leaves the assistant without agents |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_archive`

Archive an assistant and its conversation.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_checks_create`

Add a verification check to an assistant (can_act is refused via MCP).

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `actionMode` | `null \| string` | não | - | - | notify_only only; can_act is refused via MCP |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |
| `enabled` | `null \| boolean` | não | - | - | whether enabled |
| `instruction` | `string` | sim | - | - | what to verify |
| `name` | `string` | sim | - | - | check name |
| `position` | `null \| integer` | não | - | - | order position |

## `assistants_checks_delete`

Delete a verification check from an assistant.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |
| `checkId` | `string` | sim | - | - | check id |

## `assistants_checks_list`

List ordered verification checks of an assistant.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_checks_update`

Update a verification check (can_act cannot be enabled via MCP).

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `actionMode` | `null \| string` | não | - | - | notify_only only; can_act is refused via MCP |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |
| `checkId` | `string` | sim | - | - | check id |
| `enabled` | `null \| boolean` | não | - | - | enable or disable check |
| `instruction` | `null \| string` | não | - | - | new check instruction |
| `name` | `null \| string` | não | - | - | new check name |
| `position` | `null \| integer` | não | - | - | new position |

## `assistants_create`

Create a proactive assistant in a space with its folder, memoria.md and endless conversation.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agentId` | `string` | não | - | - | optional team agent id; use agentIds for more than one |
| `agentIds` | `null \| array<string>` | não | - | - | optional agents by id or handle, in order of priority, at most 5 |
| `as` | `string` | não | - | - | username to act as |
| `checks` | `null \| array<object>` | não | - | - | initial checks (always created in notify_only mode) |
| `checks[].enabled` | `null \| boolean` | não | - | - | whether the check is enabled (default true) |
| `checks[].instruction` | `string` | sim | - | - | what to verify in plain language |
| `checks[].name` | `string` | sim | - | - | check name |
| `description` | `string` | não | - | - | assistant description |
| `effort` | `string` | não | - | - | quick, normal or high |
| `icon` | `string` | não | - | - | optional icon identifier |
| `intelligence` | `string` | não | - | - | fast, balanced or capable |
| `intervalMinutes` | `integer` | não | - | - | interval in minutes (5 to 10080, default 60) |
| `model` | `string` | não | - | - | optional model override |
| `name` | `string` | sim | - | - | assistant name |
| `program` | `string` | não | - | - | optional AI program id |
| `spaceId` | `string` | sim | - | - | space id |

## `assistants_delete`

Delete an assistant and its conversation.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |
| `deleteFolder` | `boolean` | não | - | - | also delete the assistant folder on disk |

## `assistants_follow`

Follow an assistant to receive its notifications.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_followers_list`

List followers who receive notifications for an assistant.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_list`

List proactive assistants visible to the user.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `includeArchived` | `boolean` | não | - | - | include archived assistants |
| `query` | `string` | não | - | - | search by name or description |
| `spaceId` | `string` | não | - | - | filter by space id |
| `status` | `string` | não | - | - | filter by active, paused or archived |

## `assistants_memory_restore`

Restore a previous version of memoria.md.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |
| `version` | `integer` | sim | - | - | version number to restore |

## `assistants_memory_show`

Read the current memoria.md of an assistant.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_memory_update`

Update memoria.md of an assistant using optimistic version control.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |
| `authorType` | `string` | não | - | - | person, conversation, assistant or system |
| `content` | `string` | sim | - | - | new Markdown content (at most 20000 characters) |
| `expectedVersion` | `integer` | sim | - | - | last version read from memoria.md |
| `summary` | `string` | não | - | - | short summary of what changed |

## `assistants_memory_versions`

List saved historical versions of memoria.md.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_pause`

Pause periodic checks for an assistant, optionally stopping a running round.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |
| `stopRun` | `boolean` | não | - | - | also stop any verification round currently running |

## `assistants_prompt_preview`

Return the prompt context of an assistant, including chosen knowledge, always-read items, automatic suggestions and linked media.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_purge`

Preview (dryRun=true) or execute cleanup of old assistant runs, messages, attachments, and memory versions while preserving protected items.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | não | - | - | optional assistant id; omit to target all visible assistants |
| `days` | `null \| integer` | não | - | - | optional override in days for this purge |
| `dryRun` | `boolean` | não | - | - | when true, preview what would be removed without deleting |

## `assistants_recreate_folder`

Recreate a missing assistant folder and restore memoria.md.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_report`

Report the outcome, news, external actions and usage of a verification round.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |
| `externalActions` | `null \| array<string>` | não | - | - | every external action performed during this round |
| `failed` | `boolean` | não | - | - | true if the round failed |
| `hasNews` | `boolean` | não | - | - | true when the check found news requiring attention |
| `inputTokens` | `null \| integer` | não | - | - | optional input tokens spent |
| `outputTokens` | `null \| integer` | não | - | - | optional output tokens spent |
| `quotaLimited` | `boolean` | não | - | - | true if blocked by program usage quota |
| `reason` | `string` | não | - | - | short error reason when failed |
| `reportedModel` | `null \| string` | não | - | - | optional model name |
| `runId` | `string` | sim | - | - | run id |
| `summary` | `string` | sim | - | - | summary of what was verified and found |
| `totalTokens` | `null \| integer` | não | - | - | optional total tokens spent |

## `assistants_resume`

Resume periodic checks for a paused assistant.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_retention_set`

Update global or per-assistant history retention in days (0 = never purge, >= 1 = days, or null to inherit global default for an assistant).

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | não | - | - | optional assistant id; omit for global retention |
| `retentionDays` | `null \| integer` | sim | - | - | days to keep (>= 1), 0 for never purge, or null to inherit global default (assistant only) |

## `assistants_retention_show`

Show global or per-assistant history retention settings, disk footprint, first-time notice state, and recent purge logs.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | não | - | - | optional assistant id; omit for global retention |

## `assistants_run_now`

Trigger a verification round immediately.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_runs`

List recent verification rounds of an assistant.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |
| `limit` | `integer` | não | - | - | maximum runs to return |

## `assistants_send`

Send a message to an assistant in its endless conversation.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |
| `text` | `string` | sim | - | - | message text |

## `assistants_show`

Show details of an assistant including checks, runs, memory and conversation.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_stop`

Stop the currently running verification round of an assistant without pausing it.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_unarchive`

Restore an archived assistant in paused state.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_unfollow`

Stop following an assistant's notifications.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |

## `assistants_update`

Update an assistant's name, description, icon or interval.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `assistantId` | `string` | sim | - | - | assistant id |
| `description` | `null \| string` | não | - | - | new description |
| `icon` | `null \| string` | não | - | - | new icon |
| `intervalMinutes` | `null \| integer` | não | - | - | new interval in minutes (5 to 10080) |
| `name` | `null \| string` | não | - | - | new assistant name |

