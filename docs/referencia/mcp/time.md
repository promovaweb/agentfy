# MCP: `time`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **5**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `time_export_csv` | HTTP (`tasks:read`) e stdio | Return the runs of a period as CSV, for a spreadsheet, with the headings in Portuguese. |
| `time_run_adjust` | HTTP (`tasks:write`, gestão) e stdio | Correct when a run that ended began and ended. What it recorded is kept. Only owners and administrators may do it. |
| `time_run_adjust_clear` | HTTP (`tasks:write`, gestão) e stdio | Go back to the times that a run recorded. Only owners and administrators may do it. |
| `time_run_show` | HTTP (`tasks:read`) e stdio | Show the times of a run, its correction and each time that it waited for a person. |
| `time_summary` | HTTP (`tasks:read`) e stdio | Show how long the agents worked and waited for a person in a period, with the totals, the groups and the runs. Durations are in milliseconds and only of the part inside the period. Tokens are null when nobody told them. |

## `time_export_csv`

Return the runs of a period as CSV, for a spreadsheet, with the headings in Portuguese.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agents` | `null \| array<string>` | não | - | - | only the runs of these agents: the id of a member of the team or of a program |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `assigneeIds` | `null \| array<integer>` | não | - | - | only the tasks of these people |
| `dir` | `string` | não | - | - | asc or desc, which is the default |
| `from` | `string` | não | - | - | first day of a custom period, as YYYY-MM-DD |
| `groupBy` | `string` | não | - | - | day (the default), space, task, agent, model, intelligence or person |
| `offset` | `integer` | não | - | - | periods back, as a negative number |
| `period` | `string` | não | - | - | today, week (the last 7 days, the default), month (the last 30) or custom |
| `programs` | `null \| array<string>` | não | - | - | only the runs of these programs, by id |
| `sort` | `string` | não | - | - | start (the default), end, task, space, agent, model, effort, duration, waiting, tokens or outcome |
| `spaceIds` | `null \| array<string>` | não | - | - | only the runs of these spaces |
| `statuses` | `null \| array<string>` | não | - | - | running, question, done, stopped or failed |
| `timezone` | `string` | não | - | - | IANA name, such as America/Sao_Paulo; the one of the server when empty |
| `to` | `string` | não | - | - | last day of a custom period, as YYYY-MM-DD |

## `time_run_adjust`

Correct when a run that ended began and ended. What it recorded is kept. Only owners and administrators may do it.

**Acesso:** responde por HTTP com permissão `tasks:write` (apenas donos e administradores) e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `endedAt` | `string` | sim | - | - | when it ended, in RFC 3339 |
| `note` | `string` | não | - | - | why, in up to 300 characters |
| `runId` | `string` | sim | - | - | id of the run |
| `startedAt` | `string` | sim | - | - | when it began, in RFC 3339, such as 2026-12-23T10:00:00-03:00 |

## `time_run_adjust_clear`

Go back to the times that a run recorded. Only owners and administrators may do it.

**Acesso:** responde por HTTP com permissão `tasks:write` (apenas donos e administradores) e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `runId` | `string` | sim | - | - | id of the run |

## `time_run_show`

Show the times of a run, its correction and each time that it waited for a person.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `runId` | `string` | sim | - | - | id of the run |

## `time_summary`

Show how long the agents worked and waited for a person in a period, with the totals, the groups and the runs. Durations are in milliseconds and only of the part inside the period. Tokens are null when nobody told them.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agents` | `null \| array<string>` | não | - | - | only the runs of these agents: the id of a member of the team or of a program |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `assigneeIds` | `null \| array<integer>` | não | - | - | only the tasks of these people |
| `dir` | `string` | não | - | - | asc or desc, which is the default |
| `from` | `string` | não | - | - | first day of a custom period, as YYYY-MM-DD |
| `groupBy` | `string` | não | - | - | day (the default), space, task, agent, model, intelligence or person |
| `limit` | `integer` | não | - | - | how many runs to return, from 1 to 500; 50 when empty |
| `offset` | `integer` | não | - | - | periods back, as a negative number |
| `period` | `string` | não | - | - | today, week (the last 7 days, the default), month (the last 30) or custom |
| `programs` | `null \| array<string>` | não | - | - | only the runs of these programs, by id |
| `sort` | `string` | não | - | - | start (the default), end, task, space, agent, model, effort, duration, waiting, tokens or outcome |
| `spaceIds` | `null \| array<string>` | não | - | - | only the runs of these spaces |
| `statuses` | `null \| array<string>` | não | - | - | running, question, done, stopped or failed |
| `timezone` | `string` | não | - | - | IANA name, such as America/Sao_Paulo; the one of the server when empty |
| `to` | `string` | não | - | - | last day of a custom period, as YYYY-MM-DD |

