# CLI: `stats`

[Voltar ao índice do CLI](README.md)

Show agent work statistics, token usage and local program quotas

Commands neste namespace: **5** (**4** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy stats` | Show agent work statistics, token usage and local program quotas |
| `agentfy stats breakdown` | Rank work by space, agent, person or intelligence level |
| `agentfy stats heatmap` | Show the 7x24 weekly activity heatmap |
| `agentfy stats quotas` | Show remaining local quota reported by each AI program |
| `agentfy stats summary` | Show work summary and daily trend for a period |

## `agentfy stats`

```text
agentfy stats [flags]
```

Show agent work statistics, token usage and local program quotas

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy stats breakdown`

```text
agentfy stats breakdown [flags]
```

Rank work by space, agent, person or intelligence level

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--by` | - | `string` | `space` | não | space, agent, person or level |
| `--period` | - | `int` | `14` | não | period in days: 7, 14, 30 or 90 |
| `--space` | - | `string` | - | não | limit to a single space id |
| `--tz` | - | `string` | - | não | IANA time zone name; server zone when empty |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy stats heatmap`

```text
agentfy stats heatmap [flags]
```

Show the 7x24 weekly activity heatmap

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--period` | - | `int` | `14` | não | period in days: 7, 14, 30 or 90 |
| `--space` | - | `string` | - | não | limit to a single space id |
| `--tz` | - | `string` | - | não | IANA time zone name; server zone when empty |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy stats quotas`

```text
agentfy stats quotas [flags]
```

Show remaining local quota reported by each AI program

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--refresh` | - | `bool` | `false` | não | re-read local quota files now (owner and admin only) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy stats summary`

```text
agentfy stats summary [flags]
```

Show work summary and daily trend for a period

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--period` | - | `int` | `14` | não | period in days: 7, 14, 30 or 90 |
| `--space` | - | `string` | - | não | limit to a single space id |
| `--tz` | - | `string` | - | não | IANA time zone name; server zone when empty |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

