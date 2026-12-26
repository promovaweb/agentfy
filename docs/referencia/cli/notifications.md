# CLI: `notifications`

[Voltar ao índice do CLI](README.md)

See what happened to the tasks of a user, and clear it

Commands neste namespace: **4** (**3** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy notifications` | See what happened to the tasks of a user, and clear it |
| `agentfy notifications clear` | Remove one notification, or all of them, for good |
| `agentfy notifications list` | List the notifications of the user, the newest first |
| `agentfy notifications read` | Mark one notification, or all of them, as read |

## `agentfy notifications`

```text
agentfy notifications [flags]
```

See what happened to the tasks of a user, and clear it

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy notifications clear`

```text
agentfy notifications clear (<id> | --all) [flags]
```

Remove one notification, or all of them, for good

**Argumentos posicionais:** `(<id> | --all)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--all` | - | `bool` | `false` | não | every notification of the user |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy notifications list`

```text
agentfy notifications list [flags]
```

List the notifications of the user, the newest first

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--unread` | - | `bool` | `false` | não | only what the user did not read |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy notifications read`

```text
agentfy notifications read (<id> | --all) [flags]
```

Mark one notification, or all of them, as read

**Argumentos posicionais:** `(<id> | --all)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--all` | - | `bool` | `false` | não | every notification of the user |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

