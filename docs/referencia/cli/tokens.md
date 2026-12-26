# CLI: `tokens`

[Voltar ao índice do CLI](README.md)

Manage the access keys that programs use in the MCP server over HTTP

Commands neste namespace: **4** (**3** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy tokens` | Manage the access keys that programs use in the MCP server over HTTP |
| `agentfy tokens create` | Create an access key and show its value once |
| `agentfy tokens list` | List your access keys, without their values |
| `agentfy tokens revoke` | Cancel an access key at once |

## `agentfy tokens`

```text
agentfy tokens [flags]
```

Manage the access keys that programs use in the MCP server over HTTP

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tokens create`

```text
agentfy tokens create [flags]
```

Create an access key and show its value once

Create an access key and show its value once.

Permissions: tasks:read, tasks:write, files:read, files:write, schedule:write, spaces:read, install:read.
With --json, pass --reveal to get the value: nothing shows it again later.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--days` | - | `string` | `90` | não | how long it works: 30, 90, 365 or never |
| `--name` | - | `string` | - | não | where the key will be used |
| `--read-only` | - | `bool` | `false` | não | give every permission that only reads |
| `--reveal` | - | `bool` | `false` | não | include the value in the JSON output |
| `--scope` | - | `stringArray` | `[]` | não | give one permission; repeat it for more |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tokens list`

```text
agentfy tokens list [flags]
```

List your access keys, without their values

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--all` | - | `bool` | `false` | não | list the keys of everybody (owners and administrators) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tokens revoke`

```text
agentfy tokens revoke <id> [flags]
```

Cancel an access key at once

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

