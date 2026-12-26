# CLI: `brand`

[Voltar ao índice do CLI](README.md)

Show or change the name, the images and the colors of the installation

Commands neste namespace: **8** (**6** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy brand` | Show or change the name, the images and the colors of the installation |
| `agentfy brand logo` | Change the logos and the icon |
| `agentfy brand logo remove` | Take an image away |
| `agentfy brand logo set` | Send a PNG or JPEG image, up to 1 MiB |
| `agentfy brand palette` | List the palettes, or change the colors of the installation |
| `agentfy brand reset` | Go back to the original brand; the palette of each person stays |
| `agentfy brand set` | Change the name of the installation |
| `agentfy brand show` | Show the brand of the installation |

## `agentfy brand`

```text
agentfy brand [flags]
```

Show or change the name, the images and the colors of the installation

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy brand logo`

```text
agentfy brand logo [flags]
```

Change the logos and the icon

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy brand logo remove`

```text
agentfy brand logo remove --slot <light|dark|icon> [flags]
```

Take an image away

**Argumentos posicionais:** `--slot <light|dark|icon>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--slot` | - | `string` | - | sim | light (logo for light backgrounds), dark (logo for dark backgrounds) or icon |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy brand logo set`

```text
agentfy brand logo set --slot <light|dark|icon> --file <path> [flags]
```

Send a PNG or JPEG image, up to 1 MiB

**Argumentos posicionais:** `--slot <light|dark|icon> --file <path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--file` | - | `string` | - | sim | image file, or - to read stdin |
| `--slot` | - | `string` | - | sim | light (logo for light backgrounds), dark (logo for dark backgrounds) or icon |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy brand palette`

```text
agentfy brand palette [<id> | --color <#RRGGBB>] [flags]
```

List the palettes, or change the colors of the installation

**Argumentos posicionais:** `[<id> | --color <#RRGGBB>]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--check` | - | `bool` | `false` | não | calculate the colors and save nothing |
| `--color` | - | `string` | - | não | own main color, as #RRGGBB |
| `--second` | - | `string` | - | não | own second color, for the selected items, as #RRGGBB |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy brand reset`

```text
agentfy brand reset [flags]
```

Go back to the original brand; the palette of each person stays

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--only` | - | `string` | - | não | only this part: name, logo (the three images) or palette |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy brand set`

```text
agentfy brand set --name <name> [flags]
```

Change the name of the installation

**Argumentos posicionais:** `--name <name>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--name` | - | `string` | - | sim | new name, with 2 to 40 characters |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy brand show`

```text
agentfy brand show [flags]
```

Show the brand of the installation

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

