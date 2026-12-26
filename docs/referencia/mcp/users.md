# MCP: `users`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **3**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `users_invite` | Apenas local (stdio) | Create a one-time invite link for a new user with the given role (owner, admin, or member). |
| `users_list` | Apenas local (stdio) | List users with id, name, username, role, status, and last login time. Never returns password hashes. |
| `users_show` | Apenas local (stdio) | Return one user by id or username. Never returns password hashes. |

## `users_invite`

Create a one-time invite link for a new user with the given role (owner, admin, or member).

**Acesso:** apenas na máquina (stdio). Motivo: gives people access to this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `role` | `string` | sim | - | - | role for the invited user: owner, admin or member |

## `users_list`

List users with id, name, username, role, status, and last login time. Never returns password hashes.

**Acesso:** apenas na máquina (stdio). Motivo: gives people access to this server.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

## `users_show`

Return one user by id or username. Never returns password hashes.

**Acesso:** apenas na máquina (stdio). Motivo: gives people access to this server.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `integer` | não | - | - | numeric id of the user |
| `username` | `string` | não | - | - | username of the user |

