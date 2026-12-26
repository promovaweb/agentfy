# MCP: `palette`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **1**.

## `palette_preview`

Calculate a palette in both themes and save nothing. Says which color was adjusted to be easy to read, and the contrast of each pair.

**Acesso:** responde por HTTP com permissão `install:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `palette` | `object` | sim | - | - | id of palettes_list, or custom with primary and, if wanted, second, as #RRGGBB |
| `palette.id` | `string` | sim | - | - | palette id from palettes_list, or custom |
| `palette.primary` | `string` | não | - | - | primary color as #RRGGBB, only when id is custom |
| `palette.second` | `string` | não | - | - | optional secondary color as #RRGGBB for selected items, only when id is custom |

