# CLI: `time`

[Voltar ao índice do CLI](README.md)

Show how long the agents worked and waited, and correct the times of a run

Commands neste namespace: **6** (**5** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy time` | Show how long the agents worked and waited, and correct the times of a run |
| `agentfy time adjust` | Correct when a run began and ended, keeping what it recorded |
| `agentfy time adjust-clear` | Go back to the times that the run recorded |
| `agentfy time export` | Write the runs of a period as CSV, for a spreadsheet |
| `agentfy time list` | Show the time sheet of a period, with its totals |
| `agentfy time show` | Show the times of a run and each time that it waited for a person |

## `agentfy time`

```text
agentfy time [flags]
```

Show how long the agents worked and waited, and correct the times of a run

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy time adjust`

```text
agentfy time adjust <run-id> [flags]
```

Correct when a run began and ended, keeping what it recorded

**Argumentos posicionais:** `<run-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--end` | - | `string` | - | sim | when it ended, in RFC 3339 |
| `--note` | - | `string` | - | não | why, in up to 300 characters |
| `--start` | - | `string` | - | sim | when it began, in RFC 3339, such as 2026-12-23T10:00:00-03:00 |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy time adjust-clear`

```text
agentfy time adjust-clear <run-id> [flags]
```

Go back to the times that the run recorded

**Argumentos posicionais:** `<run-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy time export`

```text
agentfy time export [flags]
```

Write the runs of a period as CSV, for a spreadsheet

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `stringSlice` | `[]` | não | only the runs of these agents: the id of a member of the team or of a program |
| `--assignee` | - | `int64Slice` | `[]` | não | only the tasks of these people, by id |
| `--dir` | - | `string` | - | não | asc or desc, which is the default |
| `--format` | - | `string` | `csv` | não | csv |
| `--from` | - | `string` | - | não | first day of a custom period, as YYYY-MM-DD |
| `--group-by` | - | `string` | - | não | day (the default), space, task, agent, model, intelligence or person |
| `--offset` | - | `int` | `0` | não | periods back, as a negative number: --offset=-1 is the one before |
| `--out` | - | `string` | - | não | path of the new file; the terminal when empty |
| `--period` | - | `string` | - | não | today, week (the last 7 days, the default), month (the last 30) or custom |
| `--program` | - | `stringSlice` | `[]` | não | only the runs of these programs, by id |
| `--sort` | - | `string` | - | não | start, end, task, space, agent, model, effort, duration, waiting, tokens, outcome; start when empty |
| `--space` | - | `stringSlice` | `[]` | não | only the runs of these spaces, by id |
| `--status` | - | `stringSlice` | `[]` | não | only the runs that are running, question, done, stopped or failed |
| `--timezone` | - | `string` | - | não | IANA name, such as America/Sao_Paulo; the one of this machine when empty |
| `--to` | - | `string` | - | não | last day of a custom period, as YYYY-MM-DD |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy time list`

```text
agentfy time list [flags]
```

Show the time sheet of a period, with its totals

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `stringSlice` | `[]` | não | only the runs of these agents: the id of a member of the team or of a program |
| `--assignee` | - | `int64Slice` | `[]` | não | only the tasks of these people, by id |
| `--dir` | - | `string` | - | não | asc or desc, which is the default |
| `--from` | - | `string` | - | não | first day of a custom period, as YYYY-MM-DD |
| `--group-by` | - | `string` | - | não | day (the default), space, task, agent, model, intelligence or person |
| `--offset` | - | `int` | `0` | não | periods back, as a negative number: --offset=-1 is the one before |
| `--period` | - | `string` | - | não | today, week (the last 7 days, the default), month (the last 30) or custom |
| `--program` | - | `stringSlice` | `[]` | não | only the runs of these programs, by id |
| `--sort` | - | `string` | - | não | start, end, task, space, agent, model, effort, duration, waiting, tokens, outcome; start when empty |
| `--space` | - | `stringSlice` | `[]` | não | only the runs of these spaces, by id |
| `--status` | - | `stringSlice` | `[]` | não | only the runs that are running, question, done, stopped or failed |
| `--timezone` | - | `string` | - | não | IANA name, such as America/Sao_Paulo; the one of this machine when empty |
| `--to` | - | `string` | - | não | last day of a custom period, as YYYY-MM-DD |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy time show`

```text
agentfy time show <run-id> [flags]
```

Show the times of a run and each time that it waited for a person

**Argumentos posicionais:** `<run-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

