# MCP: `credentials`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **1**.

## `credentials_list`

List the names of the stored credentials, for owners and administrators. Never returns a value.

**Acesso:** apenas na máquina (stdio). Motivo: an app does not look after its own access.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

