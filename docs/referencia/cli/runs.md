# CLI: `runs`

[Voltar ao índice do CLI](README.md)

See each time that an agent worked on a task

Commands neste namespace: **5** (**4** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy runs` | See each time that an agent worked on a task |
| `agentfy runs deliver` | Send again a request that nobody knows whether it arrived |
| `agentfy runs list` | List the runs of a task, the newest first |
| `agentfy runs show` | Show a run and the request that it had |
| `agentfy runs usage` | Show collected token usage for a single run |

## `agentfy runs`

```text
agentfy runs [flags]
```

See each time that an agent worked on a task

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy runs deliver`

```text
agentfy runs deliver <run-id> [flags]
```

Send again a request that nobody knows whether it arrived

**Argumentos posicionais:** `<run-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy runs list`

```text
agentfy runs list --task <id> [flags]
```

List the runs of a task, the newest first

**Argumentos posicionais:** `--task <id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--cursor` | - | `string` | - | não | nextCursor of the previous page |
| `--limit` | - | `int` | `50` | não | runs per page, from 1 to 200 |
| `--task` | - | `string` | - | sim | id of the task |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy runs show`

```text
agentfy runs show <run-id> [flags]
```

Show a run and the request that it had

**Argumentos posicionais:** `<run-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy runs usage`

```text
agentfy runs usage <run-id> [flags]
```

Show collected token usage for a single run

**Argumentos posicionais:** `<run-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

