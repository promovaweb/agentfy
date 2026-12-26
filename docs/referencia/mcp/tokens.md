# MCP: `tokens`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **2**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `tokens_list` | Apenas local (stdio) | List the access keys of the person, with name, permissions, end and last use. Never returns a value. |
| `tokens_revoke` | Apenas local (stdio) | Cancel an access key at once. The program that uses it stops working, and the key does not come back. |

## `tokens_list`

List the access keys of the person, with name, permissions, end and last use. Never returns a value.

**Acesso:** apenas na máquina (stdio). Motivo: an app does not look after its own access.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `all` | `boolean` | não | - | - | those of everybody, for owners and administrators |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

## `tokens_revoke`

Cancel an access key at once. The program that uses it stops working, and the key does not come back.

**Acesso:** apenas na máquina (stdio). Motivo: an app does not look after its own access.

**Efeito:** alteração destrutiva.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id from the list |

