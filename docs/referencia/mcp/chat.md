# MCP: `chat`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **17**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `chat_archive` | HTTP (`tasks:write`) e stdio | Archive a standalone Chat conversation. |
| `chat_artifacts_create` | HTTP (`tasks:write`) e stdio | Publish an HTML artifact linked to a standalone Chat conversation. |
| `chat_artifacts_list` | HTTP (`tasks:read`) e stdio | List HTML artifacts linked to a standalone Chat conversation. |
| `chat_attachments_list` | HTTP (`tasks:read`) e stdio | List file attachments uploaded to a standalone Chat conversation. |
| `chat_context_tasks_list` | HTTP (`tasks:read`) e stdio | List automations attached as context to a conversation. |
| `chat_context_tasks_set` | HTTP (`tasks:write`) e stdio | Set the automations attached as context to a conversation. |
| `chat_create` | HTTP (`tasks:write`) e stdio | Start a new standalone Chat conversation in a space with its own folder and historico.md. |
| `chat_delete` | HTTP (`tasks:write`) e stdio | Delete a standalone Chat conversation record. The folder on disk is preserved unless deleteFolder is true. |
| `chat_interrupt` | HTTP (`tasks:write`) e stdio | Interrupt the active AI turn of a standalone Chat conversation. |
| `chat_list` | HTTP (`tasks:read`) e stdio | List standalone Chat conversations visible to the user, with optional space, state and title search filters. |
| `chat_move_to_project` | HTTP (`tasks:write`) e stdio | Move an idle standalone Chat conversation into a project in the same space. |
| `chat_promote` | HTTP (`tasks:write`) e stdio | Promote a standalone Chat conversation into a task with the request built from its history. |
| `chat_prompt_preview` | HTTP (`tasks:read`) e stdio | Return the initial prompt context of a conversation, including linked media files and descriptions. |
| `chat_rename` | HTTP (`tasks:write`) e stdio | Rename a standalone Chat conversation. |
| `chat_send` | HTTP (`tasks:write`) e stdio | Send a message to a standalone Chat conversation, continuing or resuming the program session. |
| `chat_show` | HTTP (`tasks:read`) e stdio | Show a standalone Chat conversation with its messages, folder files, artifacts and attachments. |
| `chat_unarchive` | HTTP (`tasks:write`) e stdio | Reopen an archived standalone Chat conversation. |

## `chat_archive`

Archive a standalone Chat conversation.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | conversation id |

## `chat_artifacts_create`

Publish an HTML artifact linked to a standalone Chat conversation.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agent` | `string` | não | - | - | agent name |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | conversation id |
| `description` | `string` | não | - | - | short description |
| `html` | `string` | sim | - | - | HTML content of the artifact |
| `kind` | `string` | não | - | - | artifact kind; report when empty |
| `slug` | `string` | sim | - | - | artifact slug |
| `title` | `string` | sim | - | - | artifact title |

## `chat_artifacts_list`

List HTML artifacts linked to a standalone Chat conversation.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | conversation id |

## `chat_attachments_list`

List file attachments uploaded to a standalone Chat conversation.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | conversation id |

## `chat_context_tasks_list`

List automations attached as context to a conversation.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | conversation id |

## `chat_context_tasks_set`

Set the automations attached as context to a conversation.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | conversation id |
| `taskIds` | `null \| array<string>` | sim | - | - | automation ids to include as context |

## `chat_create`

Start a new standalone Chat conversation in a space with its own folder and historico.md.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agentId` | `null \| string` | não | - | - | optional team agent id |
| `as` | `string` | não | - | - | username to act as |
| `effort` | `string` | não | - | - | quick, normal or high |
| `intelligence` | `string` | não | - | - | fast, balanced or capable |
| `message` | `string` | não | - | - | first message |
| `model` | `string` | não | - | - | optional model name |
| `program` | `string` | não | - | - | optional AI program id |
| `spaceId` | `string` | sim | - | - | space id |
| `title` | `string` | não | - | - | optional title; derived from message when empty |

## `chat_delete`

Delete a standalone Chat conversation record. The folder on disk is preserved unless deleteFolder is true.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | conversation id |
| `deleteFolder` | `boolean` | não | - | - | also remove the conversation folder on disk |

## `chat_interrupt`

Interrupt the active AI turn of a standalone Chat conversation.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | conversation id |

## `chat_list`

List standalone Chat conversations visible to the user, with optional space, state and title search filters.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `includeArchived` | `boolean` | não | - | - | include archived conversations |
| `query` | `string` | não | - | - | search conversations by title |
| `spaceId` | `string` | não | - | - | filter by space id |
| `state` | `string` | não | - | - | filter by state: active, waiting, idle or archived |

## `chat_move_to_project`

Move an idle standalone Chat conversation into a project in the same space.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | standalone conversation id |
| `projectId` | `string` | sim | - | - | destination project id |

## `chat_promote`

Promote a standalone Chat conversation into a task with the request built from its history.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | conversation id |
| `title` | `string` | não | - | - | optional override for the created task title |

## `chat_prompt_preview`

Return the initial prompt context of a conversation, including linked media files and descriptions.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | conversation id |

## `chat_rename`

Rename a standalone Chat conversation.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | conversation id |
| `title` | `string` | sim | - | - | new title |

## `chat_send`

Send a message to a standalone Chat conversation, continuing or resuming the program session.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `attachments` | `null \| array<object>` | não | - | - | optional file attachments |
| `attachments[].id` | `string` | não | - | - | optional attachment id |
| `attachments[].name` | `string` | sim | - | - | display name of the attached file |
| `attachments[].path` | `string` | sim | - | - | absolute path of the file on this machine |
| `chatId` | `string` | sim | - | - | conversation id |
| `text` | `string` | sim | - | - | message text |

## `chat_show`

Show a standalone Chat conversation with its messages, folder files, artifacts and attachments.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | conversation id |

## `chat_unarchive`

Reopen an archived standalone Chat conversation.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `chatId` | `string` | sim | - | - | conversation id |

