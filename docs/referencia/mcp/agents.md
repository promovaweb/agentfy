# MCP: `agents`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **2**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `agents_limit_set` | Apenas local (stdio) | Change how many agents may work at the same time in this server. Who is at work goes on. Only for owners and administrators. Only for people: refused in the terminal of a task. |
| `agents_limit_show` | HTTP (`tasks:read`) e stdio | Return how many agents may work at the same time in this server, how many work and wait now, and the memory and the disk in bytes. |

## `agents_limit_set`

Change how many agents may work at the same time in this server. Who is at work goes on. Only for owners and administrators. Only for people: refused in the terminal of a task.

**Acesso:** apenas na máquina (stdio). Motivo: a preference of the person or of the installation.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `maxRunning` | `integer` | sim | - | - | how many agents may work at the same time, from 1 to 64 |

## `agents_limit_show`

Return how many agents may work at the same time in this server, how many work and wait now, and the memory and the disk in bytes.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

