# CLI: `skills`

[Voltar ao índice do CLI](README.md)

Manage AI agent skills globally or inside a space

Commands neste namespace: **12** (**11** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy skills` | Manage AI agent skills globally or inside a space |
| `agentfy skills catalog` | Browse the curated recommended skills catalog |
| `agentfy skills check` | Check installed skills for newer versions without altering files |
| `agentfy skills clis` | Set the enabled AI programs for an installed skill |
| `agentfy skills history` | Show recent skill operations for a scope |
| `agentfy skills install` | Install one or more skills from a repository or from the catalog |
| `agentfy skills list` | List installed skills and built-in system skills |
| `agentfy skills preview` | Inspect skills available in a repository without installing |
| `agentfy skills remove` | Remove a third-party skill from a scope |
| `agentfy skills show` | Show details of one skill in the selected scope |
| `agentfy skills suggest` | List global and space skills combined for prompt autocomplete |
| `agentfy skills update` | Update one, several, or all installed skills in a scope |

## `agentfy skills`

```text
agentfy skills [flags]
```

Manage AI agent skills globally or inside a space

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy skills catalog`

```text
agentfy skills catalog [flags]
```

Browse the curated recommended skills catalog

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--category` | - | `string` | - | não | filter by catalog category |
| `--helps-with` | - | `string` | - | não | filter by area (artifacts, content, work) |
| `--query` | - | `string` | - | não | search by name, title, or summary |
| `--recommended` | - | `bool` | `false` | não | show only starter recommended skills |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy skills check`

```text
agentfy skills check [flags]
```

Check installed skills for newer versions without altering files

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--global` | - | `bool` | `false` | não | operate on global skills (all spaces) |
| `--space` | - | `string` | - | não | operate on skills of the given space id |
| `--status` | - | `bool` | `false` | não | show last check status without running a new check |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy skills clis`

```text
agentfy skills clis <name> [flags]
```

Set the enabled AI programs for an installed skill

**Argumentos posicionais:** `<name>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--cli` | - | `stringSlice` | `[]` | não | AI program IDs to enable |
| `--global` | - | `bool` | `false` | não | operate on global skills (all spaces) |
| `--space` | - | `string` | - | não | operate on skills of the given space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy skills history`

```text
agentfy skills history [flags]
```

Show recent skill operations for a scope

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--global` | - | `bool` | `false` | não | operate on global skills (all spaces) |
| `--limit` | - | `int` | `50` | não | maximum number of operations to display |
| `--space` | - | `string` | - | não | operate on skills of the given space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy skills install`

```text
agentfy skills install [source] [flags]
```

Install one or more skills from a repository or from the catalog

**Argumentos posicionais:** `[source]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--cli` | - | `stringSlice` | `[]` | não | AI program IDs to enable |
| `--from-catalog` | - | `stringSlice` | `[]` | não | install one or more skills by catalog ID |
| `--global` | - | `bool` | `false` | não | operate on global skills (all spaces) |
| `--skill` | - | `string` | - | não | specific skill slug inside the repository |
| `--space` | - | `string` | - | não | operate on skills of the given space id |
| `--yes` | - | `bool` | `false` | não | do not ask for confirmation |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy skills list`

```text
agentfy skills list [flags]
```

List installed skills and built-in system skills

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--global` | - | `bool` | `false` | não | operate on global skills (all spaces) |
| `--space` | - | `string` | - | não | operate on skills of the given space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy skills preview`

```text
agentfy skills preview <source> [flags]
```

Inspect skills available in a repository without installing

**Argumentos posicionais:** `<source>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--cli` | - | `stringSlice` | `[]` | não | target AI program IDs |
| `--global` | - | `bool` | `false` | não | operate on global skills (all spaces) |
| `--space` | - | `string` | - | não | operate on skills of the given space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy skills remove`

```text
agentfy skills remove <name> [flags]
```

Remove a third-party skill from a scope

**Argumentos posicionais:** `<name>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--global` | - | `bool` | `false` | não | operate on global skills (all spaces) |
| `--space` | - | `string` | - | não | operate on skills of the given space id |
| `--yes` | - | `bool` | `false` | não | do not ask for confirmation |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy skills show`

```text
agentfy skills show <name> [flags]
```

Show details of one skill in the selected scope

**Argumentos posicionais:** `<name>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--content` | - | `bool` | `false` | não | display the raw SKILL.md content |
| `--global` | - | `bool` | `false` | não | operate on global skills (all spaces) |
| `--space` | - | `string` | - | não | operate on skills of the given space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy skills suggest`

```text
agentfy skills suggest [flags]
```

List global and space skills combined for prompt autocomplete

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | space id to collect global and space skills for |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy skills update`

```text
agentfy skills update [name...] [flags]
```

Update one, several, or all installed skills in a scope

**Argumentos posicionais:** `[name...]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--global` | - | `bool` | `false` | não | operate on global skills (all spaces) |
| `--space` | - | `string` | - | não | operate on skills of the given space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

