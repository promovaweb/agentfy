# CLI: `apps`

[Voltar ao índice do CLI](README.md)

List and disconnect the apps that people authorized, such as ChatGPT and Claude

Commands neste namespace: **3** (**2** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy apps` | List and disconnect the apps that people authorized, such as ChatGPT and Claude |
| `agentfy apps disconnect` | End the access of an app at once |
| `agentfy apps list` | List the apps you authorized |

## `agentfy apps`

```text
agentfy apps [flags]
```

List and disconnect the apps that people authorized, such as ChatGPT and Claude

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy apps disconnect`

```text
agentfy apps disconnect <id> [flags]
```

End the access of an app at once

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy apps list`

```text
agentfy apps list [flags]
```

List the apps you authorized

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--all` | - | `bool` | `false` | não | list the apps of everybody (owners and administrators) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

