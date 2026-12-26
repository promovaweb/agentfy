# MCP: `collaborators`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **19**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `collaborators_brief` | HTTP (`tasks:read`) e stdio | Return the instructions that a collaborator would receive in a space or, with run, the text that a run received. |
| `collaborators_coach` | Apenas local (stdio) | Create and start a guided conversation task in a space to build a new collaborator or adjust an existing one. |
| `collaborators_create` | Apenas local (stdio) | Hire a collaborator from a job. No program opens. |
| `collaborators_duplicate` | Apenas local (stdio) | Hire somebody with the same file, without the notes. |
| `collaborators_export` | Apenas local (stdio) | Return the file of a collaborator to import on another installation. It has no people, spaces nor notes. |
| `collaborators_import` | Apenas local (stdio) | Hire or update from a file of collaborators_export. Set dryRun true to validate and preview changes before asking the person to confirm. |
| `collaborators_list` | HTTP (`tasks:read`) e stdio | List the agents of the team that the user may see, by name, and what each one is doing. |
| `collaborators_notes_add` | Apenas local (stdio) | Save something useful for the next tasks. An agent writes only in its own file and in the space of its task. |
| `collaborators_notes_list` | HTTP (`tasks:read`) e stdio | List what a collaborator remembers, of the spaces that the user sees. |
| `collaborators_notes_remove` | Apenas local (stdio) | Erase a note. |
| `collaborators_notes_update` | Apenas local (stdio) | Change the text of a note. |
| `collaborators_openings` | HTTP (`tasks:read`) e stdio | List the built-in jobs ready to hire for, across the 20 areas (fields.department), and a blank one, the last. Only owners and administrators. |
| `collaborators_performance` | HTTP (`tasks:read`) e stdio | Count what a collaborator finished in the spaces that the user sees. |
| `collaborators_remove` | Apenas local (stdio) | Take a collaborator off the team and erase its file and notes. The finished tasks keep its name. |
| `collaborators_schema` | HTTP (`tasks:read`) e stdio | Return the JSON Schema (draft 2020-12) for portable collaborator files (agentfy.collaborator/1). |
| `collaborators_show` | HTTP (`tasks:read`) e stdio | Return the whole file of a collaborator. |
| `collaborators_status` | Apenas local (stdio) | Send a collaborator away, archive it or bring it back. What it is doing goes on. |
| `collaborators_talk` | HTTP (`tasks:write`) e stdio | Send a message. The first one creates a task and starts the agent; send task to go on. Read the answer with chats_show or runs_show. |
| `collaborators_update` | Apenas local (stdio) | Change only the fields that you send. With revision, a file that changed meanwhile is refused with collaborator-changed. |

## `collaborators_brief`

Return the instructions that a collaborator would receive in a space or, with run, the text that a run received.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | não | - | - | id or handle of the collaborator; empty with run |
| `run` | `string` | não | - | - | id of a run, to see the text that it received |
| `space` | `string` | não | - | - | space of the task; empty with run |

## `collaborators_coach`

Create and start a guided conversation task in a space to build a new collaborator or adjust an existing one.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `collaborator` | `string` | não | - | - | existing collaborator id or handle to adjust; empty creates a new one |
| `space` | `string` | sim | - | - | space where the guided conversation task is created |
| `text` | `string` | não | - | - | initial description or goal written by the person |

## `collaborators_create`

Hire a collaborator from a job. No program opens.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `fields` | `object` | sim | - | - | fields that differ from the job, named as in collaborators_show; name is required in the blank one |
| `opening` | `string` | não | - | - | job from collaborators_openings; the blank one when empty |

## `collaborators_duplicate`

Hire somebody with the same file, without the notes.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id or handle of the collaborator |
| `name` | `string` | não | - | - | name of the new one |

## `collaborators_export`

Return the file of a collaborator to import on another installation. It has no people, spaces nor notes.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id or handle of the collaborator |

## `collaborators_import`

Hire or update from a file of collaborators_export. Set dryRun true to validate and preview changes before asking the person to confirm.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `dryRun` | `boolean` | não | - | - | when true, validate and preview the result and diff without saving |
| `file` | `object` | sim | - | - | what collaborators_export returned |
| `into` | `string` | não | - | - | put the file over this collaborator, which keeps its handle, spaces and people |

## `collaborators_list`

List the agents of the team that the user may see, by name, and what each one is doing.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `space` | `string` | não | - | - | only who works in this space |
| `status` | `string` | não | - | - | active, paused or archived |

## `collaborators_notes_add`

Save something useful for the next tasks. An agent writes only in its own file and in the space of its task.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `body` | `string` | sim | - | - | up to 500 characters, without keys nor passwords |
| `id` | `string` | sim | - | - | id or handle of the collaborator |
| `space` | `null \| string` | não | - | - | space of the note; when empty, the one of the task for an agent, and every space for a person |

## `collaborators_notes_list`

List what a collaborator remembers, of the spaces that the user sees.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id or handle of the collaborator |

## `collaborators_notes_remove`

Erase a note.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id or handle of the collaborator |
| `note` | `string` | sim | - | - | id of the note |

## `collaborators_notes_update`

Change the text of a note.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `body` | `string` | sim | - | - | up to 500 characters, without keys nor passwords |
| `id` | `string` | sim | - | - | id or handle of the collaborator |
| `note` | `string` | sim | - | - | id of the note |

## `collaborators_openings`

List the built-in jobs ready to hire for, across the 20 areas (fields.department), and a blank one, the last. Only owners and administrators.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

## `collaborators_performance`

Count what a collaborator finished in the spaces that the user sees.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id or handle of the collaborator |

## `collaborators_remove`

Take a collaborator off the team and erase its file and notes. The finished tasks keep its name.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `confirm` | `boolean` | não | - | - | true to erase the file and the notes, after the person agreed |
| `id` | `string` | sim | - | - | id or handle of the collaborator |

## `collaborators_schema`

Return the JSON Schema (draft 2020-12) for portable collaborator files (agentfy.collaborator/1).

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

## `collaborators_show`

Return the whole file of a collaborator.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id or handle of the collaborator |

## `collaborators_status`

Send a collaborator away, archive it or bring it back. What it is doing goes on.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id or handle of the collaborator |
| `status` | `string` | sim | - | - | active, paused or archived |

## `collaborators_talk`

Send a message. The first one creates a task and starts the agent; send task to go on. Read the answer with chats_show or runs_show.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id or handle of the collaborator |
| `space` | `string` | não | - | - | where a new conversation happens; the default space of the collaborator when empty |
| `task` | `string` | não | - | - | taskId of the conversation to go on with; a new one when empty |
| `text` | `string` | sim | - | - | the message |

## `collaborators_update`

Change only the fields that you send. With revision, a file that changed meanwhile is refused with collaborator-changed.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `fields` | `object` | sim | - | - | only the fields to change, named as in collaborators_show; a list is replaced and null clears |
| `id` | `string` | sim | - | - | id or handle of the collaborator |
| `revision` | `null \| integer` | não | - | - | revision that you read; the change is refused when the file has another one |

