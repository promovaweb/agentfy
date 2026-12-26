# MCP: `profile`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **4**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `profile_mode_get` | Apenas local (stdio) | Return the mode of the web app that one user picked: easy or advanced. The mode never changes what the role allows. |
| `profile_mode_set` | Apenas local (stdio) | Change the mode of the web app of one user to easy or advanced. Other users keep theirs. |
| `profile_palette_get` | Apenas local (stdio) | Return the colors that one user sees, and whether they follow the installation. |
| `profile_palette_set` | Apenas local (stdio) | Change the colors of one user only, or follow the installation again. The agent of a task cannot do it. |

## `profile_mode_get`

Return the mode of the web app that one user picked: easy or advanced. The mode never changes what the role allows.

**Acesso:** apenas na máquina (stdio). Motivo: a preference of the person or of the installation.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

## `profile_mode_set`

Change the mode of the web app of one user to easy or advanced. Other users keep theirs.

**Acesso:** apenas na máquina (stdio). Motivo: a preference of the person or of the installation.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `mode` | `string` | sim | - | - | web app mode for the user: easy or advanced |

## `profile_palette_get`

Return the colors that one user sees, and whether they follow the installation.

**Acesso:** apenas na máquina (stdio). Motivo: a preference of the person or of the installation.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

## `profile_palette_set`

Change the colors of one user only, or follow the installation again. The agent of a task cannot do it.

**Acesso:** apenas na máquina (stdio). Motivo: a preference of the person or of the installation.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `followsInstallation` | `boolean` | não | - | - | true, without palette, to use the colors of the installation again |
| `palette` | `null \| object` | não | - | - | id of palettes_list, or custom with primary and, if wanted, second, as #RRGGBB |
| `palette.id` | `string` | sim | - | - | palette id from palettes_list, or custom |
| `palette.primary` | `string` | não | - | - | primary color as #RRGGBB, only when id is custom |
| `palette.second` | `string` | não | - | - | optional secondary color as #RRGGBB for selected items, only when id is custom |

