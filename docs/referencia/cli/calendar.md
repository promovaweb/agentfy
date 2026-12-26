# CLI: `calendar`

[Voltar ao índice do CLI](README.md)

Inspect and reorganize scheduled tasks, repetitions and past runs

Commands neste namespace: **4** (**3** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy calendar` | Inspect and reorganize scheduled tasks, repetitions and past runs |
| `agentfy calendar duration` | Set the planned duration in minutes (15..480, step 15) |
| `agentfy calendar list` | List calendar items in a date range |
| `agentfy calendar reschedule` | Move a scheduled task, a recurring occurrence or schedule an idle task |

## `agentfy calendar`

```text
agentfy calendar [flags]
```

Inspect and reorganize scheduled tasks, repetitions and past runs

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy calendar duration`

```text
agentfy calendar duration <task-id> [flags]
```

Set the planned duration in minutes (15..480, step 15)

**Argumentos posicionais:** `<task-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--minutes` | - | `int` | `0` | sim | planned duration in minutes (15..480, multiple of 15) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy calendar list`

```text
agentfy calendar list [flags]
```

List calendar items in a date range

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--from` | - | `string` | - | sim | start of range (YYYY-MM-DD or RFC3339, required) |
| `--include-idle` | - | `bool` | `false` | não | also include idle tasks |
| `--kind` | - | `stringSlice` | `[]` | não | kinds to include: scheduled, repeat, past |
| `--space` | - | `string` | - | não | limit to one space id |
| `--to` | - | `string` | - | sim | end of range (YYYY-MM-DD or RFC3339, required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy calendar reschedule`

```text
agentfy calendar reschedule <task-id> [flags]
```

Move a scheduled task, a recurring occurrence or schedule an idle task

**Argumentos posicionais:** `<task-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--from` | - | `string` | - | não | original occurrence timestamp in RFC3339 (required for --scope once) |
| `--from-idle` | - | `bool` | `false` | não | schedule an idle task |
| `--scope` | - | `string` | - | não | for recurring tasks: once or all |
| `--to` | - | `string` | - | sim | new target timestamp in RFC3339 (required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

