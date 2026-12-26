# MCP: `apps`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **2**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `apps_disconnect` | Apenas local (stdio) | End the access of an app at once. To come back, the app has to ask the person again. |
| `apps_list` | Apenas local (stdio) | List the apps that the person authorized, such as ChatGPT and Claude, with their permissions and spaces. |

## `apps_disconnect`

End the access of an app at once. To come back, the app has to ask the person again.

**Acesso:** apenas na máquina (stdio). Motivo: an app does not look after its own access.

**Efeito:** alteração destrutiva.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id from the list |

## `apps_list`

List the apps that the person authorized, such as ChatGPT and Claude, with their permissions and spaces.

**Acesso:** apenas na máquina (stdio). Motivo: an app does not look after its own access.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `all` | `boolean` | não | - | - | those of everybody, for owners and administrators |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

