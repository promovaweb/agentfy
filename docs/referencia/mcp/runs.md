# MCP: `runs`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **4**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `runs_deliver` | HTTP (`tasks:write`) e stdio | Send the request again to the agent of a run whose delivery is unconfirmed. Look at the terminal first: when the request did arrive, the agent would get it twice. |
| `runs_list` | HTTP (`tasks:read`) e stdio | List each time that an agent worked on a task, the newest first, without the request. |
| `runs_show` | HTTP (`tasks:read`) e stdio | Return one run: its state, why it ended, the terminal and the request that it had. |
| `runs_usage` | HTTP (`tasks:read`) e stdio | Return the real token consumption collected locally for one run, or unavailable with null tokens when not reported. |

## `runs_deliver`

Send the request again to the agent of a run whose delivery is unconfirmed. Look at the terminal first: when the request did arrive, the agent would get it twice.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the run |

## `runs_list`

List each time that an agent worked on a task, the newest first, without the request.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `cursor` | `string` | não | - | - | nextCursor of the previous page |
| `limit` | `integer` | não | - | - | runs per page, from 1 to 200; 50 when empty |
| `taskId` | `string` | sim | - | - | id of the task |

## `runs_show`

Return one run: its state, why it ended, the terminal and the request that it had.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the run |

## `runs_usage`

Return the real token consumption collected locally for one run, or unavailable with null tokens when not reported.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; first active owner when empty |
| `runId` | `string` | sim | - | - | id of the run |

