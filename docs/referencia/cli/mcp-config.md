# CLI: `mcp-config`

[Voltar ao índice do CLI](README.md)

Manage the MCP servers that the AI programs use, for every space or for one

Commands neste namespace: **9** (**8** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy mcp-config` | Manage the MCP servers that the AI programs use, for every space or for one |
| `agentfy mcp-config add` | Register a server; the files change with apply |
| `agentfy mcp-config apply` | Write the files that are not up to date, after a copy of each one |
| `agentfy mcp-config diff` | Show what the next apply would write |
| `agentfy mcp-config import` | Register the servers that are already in the files |
| `agentfy mcp-config list` | List the servers and the state of each program |
| `agentfy mcp-config remove` | Remove a server and its keys; it leaves the files with apply |
| `agentfy mcp-config show` | Show one server |
| `agentfy mcp-config update` | Change the given fields of a server |

## `agentfy mcp-config`

```text
agentfy mcp-config [flags]
```

Manage the MCP servers that the AI programs use, for every space or for one

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--global` | - | `bool` | `false` | não | the servers of every space |
| `--space` | - | `string` | - | não | the servers of the given space id |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy mcp-config add`

```text
agentfy mcp-config add [flags]
```

Register a server; the files change with apply

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--arg` | - | `stringArray` | `[]` | não | argument of the command, once for each |
| `--cli` | - | `stringSlice` | `[]` | não | AI programs that use it: claude-code, codex, opencode, antigravity-cli |
| `--command` | - | `string` | - | não | command of a local server |
| `--description` | - | `string` | - | não | what it is for |
| `--env` | - | `stringArray` | `[]` | não | NAME=value of a variable that is not a secret |
| `--kind` | - | `string` | - | não | local or remote |
| `--name` | - | `string` | - | não | technical name: lowercase letters, digits and hyphens |
| `--secret-env` | - | `string` | - | não | NAME of a secret variable, whose value comes with --stdin |
| `--stdin` | - | `bool` | `false` | não | read the value of --secret-env from stdin |
| `--title` | - | `string` | - | não | name for people |
| `--url` | - | `string` | - | não | address of a remote server |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--global` | - | `bool` | `false` | não | the servers of every space |
| `--space` | - | `string` | - | não | the servers of the given space id |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy mcp-config apply`

```text
agentfy mcp-config apply [flags]
```

Write the files that are not up to date, after a copy of each one

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--cli` | - | `stringSlice` | `[]` | não | write only the files of these programs |
| `--force` | - | `bool` | `false` | não | also write the files that are invalid or were changed outside Agentfy |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--global` | - | `bool` | `false` | não | the servers of every space |
| `--space` | - | `string` | - | não | the servers of the given space id |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy mcp-config diff`

```text
agentfy mcp-config diff [flags]
```

Show what the next apply would write

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--global` | - | `bool` | `false` | não | the servers of every space |
| `--space` | - | `string` | - | não | the servers of the given space id |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy mcp-config import`

```text
agentfy mcp-config import [flags]
```

Register the servers that are already in the files

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--force` | - | `bool` | `false` | não | also change the servers that are registered with other data |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--global` | - | `bool` | `false` | não | the servers of every space |
| `--space` | - | `string` | - | não | the servers of the given space id |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy mcp-config list`

```text
agentfy mcp-config list [flags]
```

List the servers and the state of each program

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--global` | - | `bool` | `false` | não | the servers of every space |
| `--space` | - | `string` | - | não | the servers of the given space id |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy mcp-config remove`

```text
agentfy mcp-config remove <id-or-name> [flags]
```

Remove a server and its keys; it leaves the files with apply

**Argumentos posicionais:** `<id-or-name>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--yes` | - | `bool` | `false` | não | do not ask for confirmation |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--global` | - | `bool` | `false` | não | the servers of every space |
| `--space` | - | `string` | - | não | the servers of the given space id |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy mcp-config show`

```text
agentfy mcp-config show <id-or-name> [flags]
```

Show one server

**Argumentos posicionais:** `<id-or-name>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--global` | - | `bool` | `false` | não | the servers of every space |
| `--space` | - | `string` | - | não | the servers of the given space id |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy mcp-config update`

```text
agentfy mcp-config update <id-or-name> [flags]
```

Change the given fields of a server

**Argumentos posicionais:** `<id-or-name>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--arg` | - | `stringArray` | `[]` | não | argument of the command, once for each |
| `--cli` | - | `stringSlice` | `[]` | não | AI programs that use it: claude-code, codex, opencode, antigravity-cli |
| `--command` | - | `string` | - | não | command of a local server |
| `--description` | - | `string` | - | não | what it is for |
| `--env` | - | `stringArray` | `[]` | não | NAME=value of a variable that is not a secret |
| `--kind` | - | `string` | - | não | local or remote |
| `--name` | - | `string` | - | não | technical name: lowercase letters, digits and hyphens |
| `--secret-env` | - | `string` | - | não | NAME of a secret variable, whose value comes with --stdin |
| `--stdin` | - | `bool` | `false` | não | read the value of --secret-env from stdin |
| `--title` | - | `string` | - | não | name for people |
| `--unset-env` | - | `stringSlice` | `[]` | não | NAME of a variable to remove |
| `--url` | - | `string` | - | não | address of a remote server |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--global` | - | `bool` | `false` | não | the servers of every space |
| `--space` | - | `string` | - | não | the servers of the given space id |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

