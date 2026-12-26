# CLI: `assistants`

[Voltar ao índice do CLI](README.md)

Manage proactive assistants and their periodic checks

Commands neste namespace: **41** (**35** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy assistants` | Manage proactive assistants and their periodic checks |
| `agentfy assistants agents` | Manage the agents of an assistant, in order of priority |
| `agentfy assistants agents add` | Add an agent, at the end or in a position |
| `agentfy assistants agents list` | List the agents of an assistant, in order |
| `agentfy assistants agents move` | Move an agent to another position |
| `agentfy assistants agents remove` | Take an agent out of an assistant |
| `agentfy assistants agents set` | Replace the whole list, in the given order; without agents it is emptied |
| `agentfy assistants archive` | Archive an assistant |
| `agentfy assistants checks` | Manage verification checks of an assistant |
| `agentfy assistants checks create` | Add a verification check |
| `agentfy assistants checks delete` | Delete a verification check |
| `agentfy assistants checks list` | List checks of an assistant |
| `agentfy assistants checks update` | Update a verification check |
| `agentfy assistants create` | Create a proactive assistant in a space |
| `agentfy assistants delete` | Delete an assistant |
| `agentfy assistants followers` | Manage who follows an assistant for notifications |
| `agentfy assistants followers follow` | Follow an assistant |
| `agentfy assistants followers list` | List followers of an assistant |
| `agentfy assistants followers unfollow` | Unfollow an assistant |
| `agentfy assistants list` | List assistants visible to the user |
| `agentfy assistants memory` | Read and update memoria.md of an assistant |
| `agentfy assistants memory restore` | Restore an earlier version of memoria.md |
| `agentfy assistants memory show` | Show current memoria.md |
| `agentfy assistants memory update` | Update memoria.md with optimistic concurrency |
| `agentfy assistants memory versions` | List saved versions of memoria.md |
| `agentfy assistants pause` | Pause an assistant |
| `agentfy assistants prompt-preview` | Preview the prompt context of an assistant (knowledge, suggestions, media and always-read) |
| `agentfy assistants purge` | Purge old assistant history (use --dry-run to preview without deleting) |
| `agentfy assistants recreate-folder` | Recreate a missing assistant folder |
| `agentfy assistants report` | Report the result of a verification round |
| `agentfy assistants resume` | Resume a paused assistant |
| `agentfy assistants retention` | Inspect and configure how long assistant history is kept |
| `agentfy assistants retention set` | Set retention in days (or 'never', or 'default' for an assistant) |
| `agentfy assistants retention show` | Show retention settings, history size, and recent purge logs |
| `agentfy assistants run-now` | Trigger a check round immediately |
| `agentfy assistants runs` | List check rounds of an assistant |
| `agentfy assistants send` | Send a message to an assistant in its conversation |
| `agentfy assistants show` | Show assistant details |
| `agentfy assistants stop` | Stop the currently running check round of an assistant |
| `agentfy assistants unarchive` | Restore an archived assistant |
| `agentfy assistants update` | Update an assistant |

## `agentfy assistants`

```text
agentfy assistants [flags]
```

Manage proactive assistants and their periodic checks

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants agents`

```text
agentfy assistants agents [flags]
```

Manage the agents of an assistant, in order of priority

An assistant works as one that knows the files of all its agents, up to 5.
When two files disagree, the agent that comes first rules. Permissions do not
follow the order: the most careful one is worth for the whole assistant.

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants agents add`

```text
agentfy assistants agents add <assistant-id> <agent> [flags]
```

Add an agent, at the end or in a position

**Argumentos posicionais:** `<assistant-id> <agent>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--position` | - | `int` | `0` | não | position in the list, from 1 (default: the last) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants agents list`

```text
agentfy assistants agents list <assistant-id> [flags]
```

List the agents of an assistant, in order

**Argumentos posicionais:** `<assistant-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants agents move`

```text
agentfy assistants agents move <assistant-id> <agent> [flags]
```

Move an agent to another position

**Argumentos posicionais:** `<assistant-id> <agent>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--position` | - | `int` | `0` | sim | new position in the list, from 1 (required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants agents remove`

```text
agentfy assistants agents remove <assistant-id> <agent> [flags]
```

Take an agent out of an assistant

**Argumentos posicionais:** `<assistant-id> <agent>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants agents set`

```text
agentfy assistants agents set <assistant-id> [agent...] [flags]
```

Replace the whole list, in the given order; without agents it is emptied

**Argumentos posicionais:** `<assistant-id> [agent...]`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants archive`

```text
agentfy assistants archive <id> [flags]
```

Archive an assistant

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants checks`

```text
agentfy assistants checks [flags]
```

Manage verification checks of an assistant

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants checks create`

```text
agentfy assistants checks create <assistant-id> [flags]
```

Add a verification check

**Argumentos posicionais:** `<assistant-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--action-mode` | - | `string` | `notify_only` | não | notify_only or can_act (owner/admin only) |
| `--enabled` | - | `bool` | `true` | não | whether enabled |
| `--instruction` | - | `string` | - | não | what to verify |
| `--name` | - | `string` | - | não | check name |
| `--position` | - | `int` | `0` | não | order position |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants checks delete`

```text
agentfy assistants checks delete <assistant-id> <check-id> [flags]
```

Delete a verification check

**Argumentos posicionais:** `<assistant-id> <check-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants checks list`

```text
agentfy assistants checks list <assistant-id> [flags]
```

List checks of an assistant

**Argumentos posicionais:** `<assistant-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants checks update`

```text
agentfy assistants checks update <assistant-id> <check-id> [flags]
```

Update a verification check

**Argumentos posicionais:** `<assistant-id> <check-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--action-mode` | - | `string` | - | não | notify_only or can_act (owner/admin only) |
| `--enabled` | - | `bool` | `true` | não | enable/disable |
| `--instruction` | - | `string` | - | não | new instruction |
| `--name` | - | `string` | - | não | new name |
| `--position` | - | `int` | `0` | não | new position |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants create`

```text
agentfy assistants create [flags]
```

Create a proactive assistant in a space

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `stringArray` | `[]` | não | agent id or handle, in order of priority (repeat for up to 5) |
| `--check` | - | `string` | - | não | initial check instruction |
| `--check-name` | - | `string` | - | não | initial check name |
| `--description` | - | `string` | - | não | assistant description |
| `--effort` | - | `string` | - | não | quick, normal or high |
| `--icon` | - | `string` | - | não | icon identifier |
| `--intelligence` | - | `string` | - | não | fast, balanced or capable |
| `--interval` | - | `int` | `60` | não | interval in minutes (5 to 10080) |
| `--model` | - | `string` | - | não | model override |
| `--name` | - | `string` | - | não | assistant name (required) |
| `--program` | - | `string` | - | não | AI program id |
| `--space` | - | `string` | - | não | space id (required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants delete`

```text
agentfy assistants delete <id> [flags]
```

Delete an assistant

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--delete-folder` | - | `bool` | `false` | não | also remove the assistant folder on disk |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants followers`

```text
agentfy assistants followers [flags]
```

Manage who follows an assistant for notifications

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants followers follow`

```text
agentfy assistants followers follow <assistant-id> [flags]
```

Follow an assistant

**Argumentos posicionais:** `<assistant-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants followers list`

```text
agentfy assistants followers list <assistant-id> [flags]
```

List followers of an assistant

**Argumentos posicionais:** `<assistant-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants followers unfollow`

```text
agentfy assistants followers unfollow <assistant-id> [flags]
```

Unfollow an assistant

**Argumentos posicionais:** `<assistant-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants list`

```text
agentfy assistants list [flags]
```

List assistants visible to the user

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--archived` | - | `bool` | `false` | não | include archived assistants |
| `--q` | - | `string` | - | não | search by name or description |
| `--space` | - | `string` | - | não | filter by space id |
| `--status` | - | `string` | - | não | filter by status (active, paused, archived) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants memory`

```text
agentfy assistants memory [flags]
```

Read and update memoria.md of an assistant

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants memory restore`

```text
agentfy assistants memory restore <assistant-id> [flags]
```

Restore an earlier version of memoria.md

**Argumentos posicionais:** `<assistant-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--version` | - | `int` | `0` | não | version number to restore |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants memory show`

```text
agentfy assistants memory show <assistant-id> [flags]
```

Show current memoria.md

**Argumentos posicionais:** `<assistant-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants memory update`

```text
agentfy assistants memory update <assistant-id> [flags]
```

Update memoria.md with optimistic concurrency

**Argumentos posicionais:** `<assistant-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--author-type` | - | `string` | `person` | não | person, conversation, assistant or system |
| `--content` | - | `string` | - | não | new Markdown content |
| `--file` | - | `string` | - | não | read content from file |
| `--stdin` | - | `bool` | `false` | não | read content from stdin |
| `--summary` | - | `string` | - | não | short summary of change |
| `--version` | - | `int` | `0` | não | expected current version |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants memory versions`

```text
agentfy assistants memory versions <assistant-id> [flags]
```

List saved versions of memoria.md

**Argumentos posicionais:** `<assistant-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants pause`

```text
agentfy assistants pause <id> [flags]
```

Pause an assistant

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--stop-run` | - | `bool` | `false` | não | also stop any verification round currently running |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants prompt-preview`

```text
agentfy assistants prompt-preview <id> [flags]
```

Preview the prompt context of an assistant (knowledge, suggestions, media and always-read)

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants purge`

```text
agentfy assistants purge [assistant-id] [flags]
```

Purge old assistant history (use --dry-run to preview without deleting)

**Argumentos posicionais:** `[assistant-id]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--days` | - | `int` | `0` | não | override retention period in days for this run |
| `--dry-run` | - | `bool` | `false` | não | preview what would be removed without deleting anything |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants recreate-folder`

```text
agentfy assistants recreate-folder <id> [flags]
```

Recreate a missing assistant folder

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants report`

```text
agentfy assistants report <assistant-id> <run-id> [flags]
```

Report the result of a verification round

**Argumentos posicionais:** `<assistant-id> <run-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--action` | - | `stringArray` | `[]` | não | external action performed (repeatable) |
| `--failed` | - | `bool` | `false` | não | mark the round as failed |
| `--has-news` | - | `bool` | `false` | não | mark that the round found news |
| `--input-tokens` | - | `int64` | `0` | não | input tokens |
| `--model` | - | `string` | - | não | reported model |
| `--output-tokens` | - | `int64` | `0` | não | output tokens |
| `--quota-limited` | - | `bool` | `false` | não | mark as skipped due to program quota limit |
| `--reason` | - | `string` | - | não | failure reason code |
| `--summary` | - | `string` | - | não | summary of what was verified |
| `--total-tokens` | - | `int64` | `0` | não | total tokens |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants resume`

```text
agentfy assistants resume <id> [flags]
```

Resume a paused assistant

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants retention`

```text
agentfy assistants retention [flags]
```

Inspect and configure how long assistant history is kept

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants retention set`

```text
agentfy assistants retention set [assistant-id] [flags]
```

Set retention in days (or 'never', or 'default' for an assistant)

**Argumentos posicionais:** `[assistant-id]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--days` | - | `string` | - | não | retention period: number of days (>= 1), 'never', or 'default' (per-assistant) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants retention show`

```text
agentfy assistants retention show [assistant-id] [flags]
```

Show retention settings, history size, and recent purge logs

**Argumentos posicionais:** `[assistant-id]`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants run-now`

```text
agentfy assistants run-now <id> [flags]
```

Trigger a check round immediately

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants runs`

```text
agentfy assistants runs <id> [flags]
```

List check rounds of an assistant

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--limit` | - | `int` | `30` | não | maximum number of runs |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants send`

```text
agentfy assistants send <id> <message> [flags]
```

Send a message to an assistant in its conversation

**Argumentos posicionais:** `<id> <message>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants show`

```text
agentfy assistants show <id> [flags]
```

Show assistant details

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants stop`

```text
agentfy assistants stop <id> [flags]
```

Stop the currently running check round of an assistant

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants unarchive`

```text
agentfy assistants unarchive <id> [flags]
```

Restore an archived assistant

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy assistants update`

```text
agentfy assistants update <id> [flags]
```

Update an assistant

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--description` | - | `string` | - | não | new description |
| `--icon` | - | `string` | - | não | new icon |
| `--interval` | - | `int` | `60` | não | new interval in minutes |
| `--name` | - | `string` | - | não | new name |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

