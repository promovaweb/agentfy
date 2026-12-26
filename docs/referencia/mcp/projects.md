# MCP: `projects`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **21**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `projects_agents_add` | HTTP (`tasks:write`) e stdio | Associate an agent that serves the project's space. |
| `projects_agents_list` | HTTP (`tasks:read`) e stdio | List agents associated with a project. |
| `projects_agents_remove` | HTTP (`tasks:write`) e stdio | Remove an agent association from a project. |
| `projects_archive` | HTTP (`tasks:write`) e stdio | Archive a project and pause active schedules of its linked automations. |
| `projects_automations_attach` | HTTP (`tasks:write`) e stdio | Link an existing automation in the same space to a project. |
| `projects_automations_detach` | HTTP (`tasks:write`) e stdio | Unlink an automation from a project. |
| `projects_automations_list` | HTTP (`tasks:read`) e stdio | List automations (tasks) linked to a project. |
| `projects_conversations_create` | HTTP (`tasks:write`) e stdio | Start a new conversation inside a project, receiving the project's shared memory. |
| `projects_conversations_list` | HTTP (`tasks:read`) e stdio | List conversations belonging to a project. |
| `projects_create` | HTTP (`tasks:write`) e stdio | Create a new project inside a space with its folder, arquivos/, conversas/ and contexto.md. |
| `projects_delete` | HTTP (`tasks:write`) e stdio | Delete a project record (preserving its folder on disk unless deleteFolder is true). |
| `projects_list` | HTTP (`tasks:read`) e stdio | List projects visible to the user, with optional space and text filters. |
| `projects_memory_restore` | HTTP (`tasks:write`) e stdio | Restore an earlier version of contexto.md as a new version. |
| `projects_memory_show` | HTTP (`tasks:read`) e stdio | Read the current contexto.md and version number of a project. |
| `projects_memory_update` | HTTP (`tasks:write`) e stdio | Update contexto.md using optimistic concurrency (expectedVersion), enforcing the 20,000-character limit and secret protection. |
| `projects_memory_versions` | HTTP (`tasks:read`) e stdio | List up to the 20 latest stored versions of a project's contexto.md. |
| `projects_prompt_preview` | HTTP (`tasks:read`) e stdio | Return the prompt context of a project, including chosen knowledge, always-read items, automatic suggestions and linked media. |
| `projects_recreate_folder` | HTTP (`tasks:write`) e stdio | Recreate a missing project folder and restore contexto.md from the latest stored version. |
| `projects_show` | HTTP (`tasks:read`) e stdio | Show a project with its memory, files, associated agents and linked automations. |
| `projects_unarchive` | HTTP (`tasks:write`) e stdio | Reopen an archived project. |
| `projects_update` | HTTP (`tasks:write`) e stdio | Update a project's name, description or icon while keeping its folder path. |

## `projects_agents_add`

Associate an agent that serves the project's space.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agentId` | `string` | sim | - | - | agent (collaborator) id |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |

## `projects_agents_list`

List agents associated with a project.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |

## `projects_agents_remove`

Remove an agent association from a project.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agentId` | `string` | sim | - | - | agent (collaborator) id |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |

## `projects_archive`

Archive a project and pause active schedules of its linked automations.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |

## `projects_automations_attach`

Link an existing automation in the same space to a project.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |
| `taskId` | `string` | sim | - | - | automation (task) id |

## `projects_automations_detach`

Unlink an automation from a project.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |
| `taskId` | `string` | sim | - | - | automation (task) id |

## `projects_automations_list`

List automations (tasks) linked to a project.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |

## `projects_conversations_create`

Start a new conversation inside a project, receiving the project's shared memory.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agentId` | `null \| string` | não | - | - | optional associated agent id |
| `as` | `string` | não | - | - | username to act as |
| `contextTaskIds` | `null \| array<string>` | não | - | - | optional automation ids to include as context |
| `effort` | `string` | não | - | - | quick, normal or high |
| `intelligence` | `string` | não | - | - | fast, balanced or capable |
| `message` | `string` | não | - | - | first message |
| `model` | `string` | não | - | - | optional model name |
| `program` | `string` | não | - | - | optional AI program id |
| `projectId` | `string` | sim | - | - | project id |
| `title` | `string` | não | - | - | optional conversation title |

## `projects_conversations_list`

List conversations belonging to a project.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `includeArchived` | `boolean` | não | - | - | include archived conversations |
| `projectId` | `string` | sim | - | - | project id |
| `query` | `string` | não | - | - | search by title |

## `projects_create`

Create a new project inside a space with its folder, arquivos/, conversas/ and contexto.md.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `description` | `string` | não | - | - | project goal or description |
| `icon` | `string` | não | - | - | optional icon identifier |
| `name` | `string` | sim | - | - | project name |
| `spaceId` | `string` | sim | - | - | space id |

## `projects_delete`

Delete a project record (preserving its folder on disk unless deleteFolder is true).

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `deleteFolder` | `boolean` | não | - | - | also remove the project folder on disk |
| `projectId` | `string` | sim | - | - | project id |

## `projects_list`

List projects visible to the user, with optional space and text filters.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `includeArchived` | `boolean` | não | - | - | include archived projects |
| `query` | `string` | não | - | - | search by name or description |
| `spaceId` | `string` | não | - | - | filter by space id |

## `projects_memory_restore`

Restore an earlier version of contexto.md as a new version.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |
| `version` | `integer` | sim | - | - | version number to restore |

## `projects_memory_show`

Read the current contexto.md and version number of a project.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |

## `projects_memory_update`

Update contexto.md using optimistic concurrency (expectedVersion), enforcing the 20,000-character limit and secret protection.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `authorId` | `string` | não | - | - | author identifier |
| `authorName` | `string` | não | - | - | author display name |
| `authorType` | `string` | não | - | - | person, conversation, automation or system |
| `content` | `string` | sim | - | - | new Markdown content (at most 20000 characters) |
| `expectedVersion` | `integer` | sim | - | - | last version read from contexto.md |
| `projectId` | `string` | sim | - | - | project id |
| `summary` | `string` | não | - | - | short summary of what changed |

## `projects_memory_versions`

List up to the 20 latest stored versions of a project's contexto.md.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |

## `projects_prompt_preview`

Return the prompt context of a project, including chosen knowledge, always-read items, automatic suggestions and linked media.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |

## `projects_recreate_folder`

Recreate a missing project folder and restore contexto.md from the latest stored version.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |

## `projects_show`

Show a project with its memory, files, associated agents and linked automations.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |

## `projects_unarchive`

Reopen an archived project.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `projectId` | `string` | sim | - | - | project id |

## `projects_update`

Update a project's name, description or icon while keeping its folder path.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `description` | `null \| string` | não | - | - | new project description |
| `icon` | `null \| string` | não | - | - | new icon identifier |
| `name` | `null \| string` | não | - | - | new project name |
| `projectId` | `string` | sim | - | - | project id |

