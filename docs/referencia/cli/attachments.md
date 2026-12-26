# CLI: `attachments`

[Voltar ao índice do CLI](README.md)

Manage the files attached to a task

Commands neste namespace: **7** (**6** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy attachments` | Manage the files attached to a task |
| `agentfy attachments add` | Save a copy of a local file in a task |
| `agentfy attachments get` | Copy the file of an attachment to a new local file |
| `agentfy attachments list` | List the files of a task, the oldest first |
| `agentfy attachments remove` | Delete an attachment and its file |
| `agentfy attachments send` | Send a saved file to the terminal where an agent works on the task |
| `agentfy attachments show` | Show one attachment and where its file is |

## `agentfy attachments`

```text
agentfy attachments [flags]
```

Manage the files attached to a task

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy attachments add`

```text
agentfy attachments add <task-id> <file> [flags]
```

Save a copy of a local file in a task

**Argumentos posicionais:** `<task-id> <file>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `string` | - | não | name of the agent that made the file |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy attachments get`

```text
agentfy attachments get <attachment-id> --out <path> [flags]
```

Copy the file of an attachment to a new local file

**Argumentos posicionais:** `<attachment-id> --out <path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--out` | - | `string` | - | sim | path of the new file |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy attachments list`

```text
agentfy attachments list <task-id> [flags]
```

List the files of a task, the oldest first

**Argumentos posicionais:** `<task-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy attachments remove`

```text
agentfy attachments remove <attachment-id> [flags]
```

Delete an attachment and its file

**Argumentos posicionais:** `<attachment-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy attachments send`

```text
agentfy attachments send <attachment-id> [flags]
```

Send a saved file to the terminal where an agent works on the task

**Argumentos posicionais:** `<attachment-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--message` | - | `string` | - | não | text for the agent, next to the path of the file |
| `--no-notify` | - | `bool` | `false` | não | copy the file without writing in the terminal |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy attachments show`

```text
agentfy attachments show <attachment-id> [flags]
```

Show one attachment and where its file is

**Argumentos posicionais:** `<attachment-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

