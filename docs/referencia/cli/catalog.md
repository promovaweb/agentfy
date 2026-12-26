# CLI: `catalog`

[Voltar ao índice do CLI](README.md)

Browse, validate and install agents and artifact kinds from the public catalog

Commands neste namespace: **15** (**12** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy catalog` | Browse, validate and install agents and artifact kinds from the public catalog |
| `agentfy catalog agents` | Browse, hire and update agents from the public catalog |
| `agentfy catalog agents install` | Hire an agent from the catalog |
| `agentfy catalog agents list` | List agents available in the catalog |
| `agentfy catalog agents show` | Show full metadata and agent sheet before hiring |
| `agentfy catalog agents update` | Preview or apply a catalog update to a hired agent |
| `agentfy catalog artifacts` | Browse, install, update and remove artifact kinds from the public catalog |
| `agentfy catalog artifacts install` | Install an artifact kind from the catalog |
| `agentfy catalog artifacts list` | List artifact kinds available in the catalog |
| `agentfy catalog artifacts remove` | Remove an installed artifact kind (built-in kinds cannot be removed) |
| `agentfy catalog artifacts show` | Show metadata, instructions and template for an artifact kind |
| `agentfy catalog artifacts update` | Update an installed artifact kind from the catalog |
| `agentfy catalog history` | List catalog installation, update and removal history |
| `agentfy catalog settings` | Show or update the public catalog settings |
| `agentfy catalog validate` | Validate a local agent or artifact kind folder before contributing |

## `agentfy catalog`

```text
agentfy catalog [flags]
```

Browse, validate and install agents and artifact kinds from the public catalog

Browse, validate and install agents and artifact kinds from the public catalog.

Reads from the configured repository (default promovaweb/agentfy), caches
locally with ETag and SHA-256 verification, and falls back to cache and embedded
defaults when offline.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog agents`

```text
agentfy catalog agents [flags]
```

Browse, hire and update agents from the public catalog

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog agents install`

```text
agentfy catalog agents install <area>/<slug> [flags]
```

Hire an agent from the catalog

**Argumentos posicionais:** `<area>/<slug>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog agents list`

```text
agentfy catalog agents list [flags]
```

List agents available in the catalog

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--area` | - | `string` | - | não | filter by area (content, marketing, support, sales, sites, reports, admin, code, social, video, design, finance, legal, people, product, success, management, mentors, tools, integrations) |
| `--q` | - | `string` | - | não | search by text |
| `--refresh` | - | `bool` | `false` | não | force checking the remote catalog now |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog agents show`

```text
agentfy catalog agents show <area>/<slug> [flags]
```

Show full metadata and agent sheet before hiring

**Argumentos posicionais:** `<area>/<slug>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--refresh` | - | `bool` | `false` | não | force checking the remote catalog now |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog agents update`

```text
agentfy catalog agents update <area>/<slug> --agent <id> [--dry-run] [flags]
```

Preview or apply a catalog update to a hired agent

**Argumentos posicionais:** `<area>/<slug> --agent <id> [--dry-run]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `string` | - | sim | id or handle of the hired agent to update |
| `--dry-run` | - | `bool` | `false` | não | show differences without saving |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog artifacts`

```text
agentfy catalog artifacts [flags]
```

Browse, install, update and remove artifact kinds from the public catalog

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog artifacts install`

```text
agentfy catalog artifacts install <slug> [flags]
```

Install an artifact kind from the catalog

**Argumentos posicionais:** `<slug>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog artifacts list`

```text
agentfy catalog artifacts list [flags]
```

List artifact kinds available in the catalog

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--category` | - | `string` | - | não | filter by category (read, see, show, check) |
| `--q` | - | `string` | - | não | search by text |
| `--refresh` | - | `bool` | `false` | não | force checking the remote catalog now |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog artifacts remove`

```text
agentfy catalog artifacts remove <slug> [flags]
```

Remove an installed artifact kind (built-in kinds cannot be removed)

**Argumentos posicionais:** `<slug>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog artifacts show`

```text
agentfy catalog artifacts show <slug> [flags]
```

Show metadata, instructions and template for an artifact kind

**Argumentos posicionais:** `<slug>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--refresh` | - | `bool` | `false` | não | force checking the remote catalog now |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog artifacts update`

```text
agentfy catalog artifacts update <slug> [flags]
```

Update an installed artifact kind from the catalog

**Argumentos posicionais:** `<slug>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog history`

```text
agentfy catalog history [flags]
```

List catalog installation, update and removal history

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--limit` | - | `int` | `50` | não | maximum number of entries |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog settings`

```text
agentfy catalog settings [flags]
```

Show or update the public catalog settings

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--base-url` | - | `string` | - | não | catalog repository raw base URL |
| `--refresh-minutes` | - | `int` | `0` | não | cache refresh interval in minutes |
| `--timeout-seconds` | - | `int` | `0` | não | HTTP timeout in seconds |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy catalog validate`

```text
agentfy catalog validate <folder> [flags]
```

Validate a local agent or artifact kind folder before contributing

**Argumentos posicionais:** `<folder>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

