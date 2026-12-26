# CLI: `profile`

[Voltar ao índice do CLI](README.md)

Show or change the preferences of one user

Commands neste namespace: **3** (**2** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy profile` | Show or change the preferences of one user |
| `agentfy profile mode` | Show the mode of the web app, or change it with --set |
| `agentfy profile palette` | Show the colors that one user sees, or change them for that user only |

## `agentfy profile`

```text
agentfy profile [flags]
```

Show or change the preferences of one user

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy profile mode`

```text
agentfy profile mode [flags]
```

Show the mode of the web app, or change it with --set

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--set` | - | `string` | - | não | new mode (easy or advanced) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy profile palette`

```text
agentfy profile palette [<id> | --color <#RRGGBB> | --follow] [flags]
```

Show the colors that one user sees, or change them for that user only

**Argumentos posicionais:** `[<id> | --color <#RRGGBB> | --follow]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--color` | - | `string` | - | não | own main color, as #RRGGBB |
| `--follow` | - | `bool` | `false` | não | use the colors of the installation again |
| `--second` | - | `string` | - | não | own second color, for the selected items, as #RRGGBB |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

