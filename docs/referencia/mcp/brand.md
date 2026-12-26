# MCP: `brand`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **5**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `brand_logo_remove` | Apenas local (stdio) | Take a logo or the icon away. Needs an owner or admin. The agent of a task cannot do it. |
| `brand_logo_set` | Apenas local (stdio) | Use an image file of this machine as a logo or as the icon, for everyone. PNG or JPEG only. Needs an owner or admin. The agent of a task cannot do it. |
| `brand_reset` | Apenas local (stdio) | Take the brand, or one part of it, back to the original. The palette of each person stays. Needs an owner or admin. The agent of a task cannot do it. |
| `brand_set` | Apenas local (stdio) | Change the name, the colors, or both, of this installation, for everyone. Needs an owner or admin. The agent of a task cannot do it. |
| `brand_show` | HTTP (`install:read`) e stdio | Return the name, the images and the colors of this installation. An owner or admin also gets what was chosen, by whom and when. |

## `brand_logo_remove`

Take a logo or the icon away. Needs an owner or admin. The agent of a task cannot do it.

**Acesso:** apenas na máquina (stdio). Motivo: a preference of the person or of the installation.

**Efeito:** alteração destrutiva.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `slot` | `string` | sim | - | - | light, dark or icon |

## `brand_logo_set`

Use an image file of this machine as a logo or as the icon, for everyone. PNG or JPEG only. Needs an owner or admin. The agent of a task cannot do it.

**Acesso:** apenas na máquina (stdio). Motivo: reads any file of this computer by its path.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `path` | `string` | sim | - | - | absolute path of a PNG or JPEG file on this machine, up to 1 MiB |
| `slot` | `string` | sim | - | - | light (logo for light backgrounds), dark (logo for dark backgrounds) or icon |

## `brand_reset`

Take the brand, or one part of it, back to the original. The palette of each person stays. Needs an owner or admin. The agent of a task cannot do it.

**Acesso:** apenas na máquina (stdio). Motivo: a preference of the person or of the installation.

**Efeito:** alteração destrutiva.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `only` | `string` | não | - | - | name, logo (the three images) or palette; everything when empty |

## `brand_set`

Change the name, the colors, or both, of this installation, for everyone. Needs an owner or admin. The agent of a task cannot do it.

**Acesso:** apenas na máquina (stdio). Motivo: a preference of the person or of the installation.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `name` | `null \| string` | não | - | - | 2 to 40 characters in one line |
| `palette` | `null \| object` | não | - | - | id of palettes_list, or custom with primary and, if wanted, second, as #RRGGBB |
| `palette.id` | `string` | sim | - | - | palette id from palettes_list, or custom |
| `palette.primary` | `string` | não | - | - | primary color as #RRGGBB, only when id is custom |
| `palette.second` | `string` | não | - | - | optional secondary color as #RRGGBB for selected items, only when id is custom |

## `brand_show`

Return the name, the images and the colors of this installation. An owner or admin also gets what was chosen, by whom and when.

**Acesso:** responde por HTTP com permissão `install:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

