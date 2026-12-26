# MCP: `notifications`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **3**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `notifications_clear` | HTTP (`tasks:write`) e stdio | Remove one notification, or all of them, from the list of the user. They do not come back. The tasks stay as they are. |
| `notifications_list` | HTTP (`tasks:read`) e stdio | List what happened to the tasks of the user, the newest first: questions, steps to check, tasks that finished and what failed. |
| `notifications_read` | HTTP (`tasks:write`) e stdio | Mark one notification, or all of them, as read. It returns how many are left unread. |

## `notifications_clear`

Remove one notification, or all of them, from the list of the user. They do not come back. The tasks stay as they are.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `all` | `boolean` | não | - | - | every notification of the user |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | não | - | - | id of the notification, from notifications_list; give this or all |

## `notifications_list`

List what happened to the tasks of the user, the newest first: questions, steps to check, tasks that finished and what failed.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `unreadOnly` | `boolean` | não | - | - | only what the user did not read |

## `notifications_read`

Mark one notification, or all of them, as read. It returns how many are left unread.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `all` | `boolean` | não | - | - | every notification of the user |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | não | - | - | id of the notification, from notifications_list; give this or all |

