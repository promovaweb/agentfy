# CLI: `projects`

[Voltar ao índice do CLI](README.md)

Manage projects with shared memory, files, agents, conversations and automations

Commands neste namespace: **26** (**21** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy projects` | Manage projects with shared memory, files, agents, conversations and automations |
| `agentfy projects agents` | Manage agents associated with a project |
| `agentfy projects agents add` | Associate an agent with a project |
| `agentfy projects agents list` | List agents associated with a project |
| `agentfy projects agents remove` | Remove an agent from a project |
| `agentfy projects archive` | Archive a project and pause active schedules of its automations |
| `agentfy projects automations` | Manage automations linked to a project |
| `agentfy projects automations attach` | Link an existing automation to a project |
| `agentfy projects automations detach` | Unlink an automation from a project |
| `agentfy projects automations list` | List automations linked to a project |
| `agentfy projects conversations` | List and create conversations inside a project |
| `agentfy projects conversations create` | Start a new conversation inside a project |
| `agentfy projects conversations list` | List conversations belonging to a project |
| `agentfy projects create` | Create a new project inside a space |
| `agentfy projects delete` | Delete a project record (preserving its folder unless --delete-folder is set) |
| `agentfy projects list` | List projects visible to the user |
| `agentfy projects memory` | Read, update, list versions and restore project memory (contexto.md) |
| `agentfy projects memory restore` | Restore an earlier version of project memory |
| `agentfy projects memory show` | Show current project memory |
| `agentfy projects memory update` | Update project memory with optimistic concurrency (--version) |
| `agentfy projects memory versions` | List stored versions of project memory (up to 20) |
| `agentfy projects prompt-preview` | Preview the prompt context of a project (knowledge, suggestions, media and always-read) |
| `agentfy projects recreate-folder` | Recreate a missing project folder and restore contexto.md |
| `agentfy projects show` | Show a project with its memory, files, agents and automations |
| `agentfy projects unarchive` | Reopen an archived project |
| `agentfy projects update` | Update a project's name, description or icon without moving its folder |

## `agentfy projects`

```text
agentfy projects [flags]
```

Manage projects with shared memory, files, agents, conversations and automations

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects agents`

```text
agentfy projects agents [flags]
```

Manage agents associated with a project

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects agents add`

```text
agentfy projects agents add <project-id> [flags]
```

Associate an agent with a project

**Argumentos posicionais:** `<project-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `string` | - | não | agent id (required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects agents list`

```text
agentfy projects agents list <project-id> [flags]
```

List agents associated with a project

**Argumentos posicionais:** `<project-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects agents remove`

```text
agentfy projects agents remove <project-id> [flags]
```

Remove an agent from a project

**Argumentos posicionais:** `<project-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `string` | - | não | agent id (required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects archive`

```text
agentfy projects archive <id> [flags]
```

Archive a project and pause active schedules of its automations

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects automations`

```text
agentfy projects automations [flags]
```

Manage automations linked to a project

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects automations attach`

```text
agentfy projects automations attach <project-id> [flags]
```

Link an existing automation to a project

**Argumentos posicionais:** `<project-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--task` | - | `string` | - | não | automation (task) id (required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects automations detach`

```text
agentfy projects automations detach <project-id> [flags]
```

Unlink an automation from a project

**Argumentos posicionais:** `<project-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--task` | - | `string` | - | não | automation (task) id (required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects automations list`

```text
agentfy projects automations list <project-id> [flags]
```

List automations linked to a project

**Argumentos posicionais:** `<project-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects conversations`

```text
agentfy projects conversations [flags]
```

List and create conversations inside a project

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects conversations create`

```text
agentfy projects conversations create <project-id> [flags]
```

Start a new conversation inside a project

**Argumentos posicionais:** `<project-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `string` | - | não | optional agent id |
| `--context-task` | - | `stringSlice` | `[]` | não | automation ids to include as context |
| `--effort` | - | `string` | - | não | quick, normal or high |
| `--intelligence` | - | `string` | - | não | fast, balanced or capable |
| `--message` | - | `string` | - | não | first message |
| `--model` | - | `string` | - | não | model name |
| `--program` | - | `string` | - | não | AI program id |
| `--title` | - | `string` | - | não | conversation title |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects conversations list`

```text
agentfy projects conversations list <project-id> [flags]
```

List conversations belonging to a project

**Argumentos posicionais:** `<project-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--archived` | - | `bool` | `false` | não | include archived conversations |
| `--q` | - | `string` | - | não | search by title |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects create`

```text
agentfy projects create [flags]
```

Create a new project inside a space

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--description` | - | `string` | - | não | project goal or description |
| `--icon` | - | `string` | - | não | optional icon identifier |
| `--name` | - | `string` | - | não | project name (required) |
| `--space` | - | `string` | - | não | space id (required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects delete`

```text
agentfy projects delete <id> [flags]
```

Delete a project record (preserving its folder unless --delete-folder is set)

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--delete-folder` | - | `bool` | `false` | não | also remove the project folder on disk |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects list`

```text
agentfy projects list [flags]
```

List projects visible to the user

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--archived` | - | `bool` | `false` | não | include archived projects |
| `--q` | - | `string` | - | não | search by name or description |
| `--space` | - | `string` | - | não | filter by space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects memory`

```text
agentfy projects memory [flags]
```

Read, update, list versions and restore project memory (contexto.md)

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects memory restore`

```text
agentfy projects memory restore <project-id> [flags]
```

Restore an earlier version of project memory

**Argumentos posicionais:** `<project-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--version` | - | `int` | `0` | não | version number to restore (required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects memory show`

```text
agentfy projects memory show <project-id> [flags]
```

Show current project memory

**Argumentos posicionais:** `<project-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects memory update`

```text
agentfy projects memory update <project-id> [flags]
```

Update project memory with optimistic concurrency (--version)

**Argumentos posicionais:** `<project-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--author-id` | - | `string` | - | não | author identifier |
| `--author-name` | - | `string` | - | não | author display name |
| `--author-type` | - | `string` | - | não | person, conversation, automation or system |
| `--file` | - | `string` | - | não | read new content from a local file |
| `--summary` | - | `string` | - | não | short summary of what changed |
| `--text` | - | `string` | - | não | new Markdown content |
| `--version` | - | `int` | `0` | não | expected current version (required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects memory versions`

```text
agentfy projects memory versions <project-id> [flags]
```

List stored versions of project memory (up to 20)

**Argumentos posicionais:** `<project-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects prompt-preview`

```text
agentfy projects prompt-preview <id> [flags]
```

Preview the prompt context of a project (knowledge, suggestions, media and always-read)

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects recreate-folder`

```text
agentfy projects recreate-folder <id> [flags]
```

Recreate a missing project folder and restore contexto.md

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects show`

```text
agentfy projects show <id> [flags]
```

Show a project with its memory, files, agents and automations

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects unarchive`

```text
agentfy projects unarchive <id> [flags]
```

Reopen an archived project

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy projects update`

```text
agentfy projects update <id> [flags]
```

Update a project's name, description or icon without moving its folder

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--description` | - | `string` | - | não | new project description |
| `--icon` | - | `string` | - | não | new icon identifier |
| `--name` | - | `string` | - | não | new project name |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

