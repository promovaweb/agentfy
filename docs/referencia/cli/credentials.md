# CLI: `credentials`

[Voltar ao índice do CLI](README.md)

Keep the keys of other services encrypted; no command shows a value

Commands neste namespace: **4** (**3** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy credentials` | Keep the keys of other services encrypted; no command shows a value |
| `agentfy credentials list` | List the names of the credentials |
| `agentfy credentials remove` | Erase a credential |
| `agentfy credentials set` | Store a credential, or change its value, read from stdin |

## `agentfy credentials`

```text
agentfy credentials [flags]
```

Keep the keys of other services encrypted; no command shows a value

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy credentials list`

```text
agentfy credentials list [flags]
```

List the names of the credentials

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy credentials remove`

```text
agentfy credentials remove <name> [flags]
```

Erase a credential

**Argumentos posicionais:** `<name>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--yes` | - | `bool` | `false` | não | do not ask for confirmation |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy credentials set`

```text
agentfy credentials set <name> --stdin [flags]
```

Store a credential, or change its value, read from stdin

**Argumentos posicionais:** `<name> --stdin`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--stdin` | - | `bool` | `false` | não | read the value from stdin |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

