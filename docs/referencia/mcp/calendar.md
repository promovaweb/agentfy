# MCP: `calendar`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **3**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `calendar_duration_set` | HTTP (`schedule:write`) e stdio | Set the planned duration in minutes (15..480, multiple of 15) for a scheduled task. |
| `calendar_list` | HTTP (`schedule:write`) e stdio | List scheduled tasks, recurring occurrences and past runs in a date range, optionally with idle tasks. A past item with the outcome skipped is a round that did not run, with the reason. |
| `calendar_reschedule` | HTTP (`schedule:write`) e stdio | Move a scheduled task, move a recurring occurrence (once or all), or schedule an idle task. |

## `calendar_duration_set`

Set the planned duration in minutes (15..480, multiple of 15) for a scheduled task.

**Acesso:** responde por HTTP com permissão `schedule:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `durationMin` | `integer` | sim | - | - | planned duration in minutes (15..480, multiple of 15) |
| `taskId` | `string` | sim | - | - | id of the scheduled task |

## `calendar_list`

List scheduled tasks, recurring occurrences and past runs in a date range, optionally with idle tasks. A past item with the outcome skipped is a round that did not run, with the reason.

**Acesso:** responde por HTTP com permissão `schedule:write` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `from` | `string` | sim | - | - | start of range in RFC3339 |
| `includeIdle` | `boolean` | não | - | - | also return idle tasks |
| `kinds` | `null \| array<string>` | não | - | - | item kinds to include: scheduled, repeat, past |
| `spaceId` | `string` | não | - | - | only items of this space |
| `to` | `string` | sim | - | - | end of range in RFC3339 (max 366 days after from) |

## `calendar_reschedule`

Move a scheduled task, move a recurring occurrence (once or all), or schedule an idle task.

**Acesso:** responde por HTTP com permissão `schedule:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `fromIdle` | `boolean` | não | - | - | schedule an idle task |
| `newAt` | `string` | sim | - | - | target timestamp in RFC3339 |
| `oldAt` | `string` | não | - | - | original occurrence timestamp in RFC3339 (required for scope=once) |
| `scope` | `string` | não | - | - | for recurring tasks: once or all |
| `taskId` | `string` | sim | - | - | id of the task to move or schedule |

