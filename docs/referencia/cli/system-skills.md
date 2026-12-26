# CLI: `system-skills`

[Voltar ao índice do CLI](README.md)

Inspect and synchronize built-in Agentfy system skills

Commands neste namespace: **7** (**6** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy system-skills` | Inspect and synchronize built-in Agentfy system skills |
| `agentfy system-skills check` | Check the configured repository for system skill updates |
| `agentfy system-skills config` | Configure automatic system skill synchronization for a space |
| `agentfy system-skills list` | List built-in system skills and their sync status |
| `agentfy system-skills settings` | Show or update system skills repository and auto-update settings |
| `agentfy system-skills show` | Show metadata and Markdown content of one built-in system skill |
| `agentfy system-skills sync` | Synchronize built-in system skills offline into the selected scope |

## `agentfy system-skills`

```text
agentfy system-skills [flags]
```

Inspect and synchronize built-in Agentfy system skills

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy system-skills check`

```text
agentfy system-skills check [flags]
```

Check the configured repository for system skill updates

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--apply` | - | `bool` | `false` | não | apply updates immediately even when auto_update is off |
| `--global` | - | `bool` | `false` | não | check global system skills |
| `--space` | - | `string` | - | não | check system skills in the given space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy system-skills config`

```text
agentfy system-skills config [flags]
```

Configure automatic system skill synchronization for a space

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--auto-sync` | - | `bool` | `true` | não | enable or disable automatic synchronization |
| `--space` | - | `string` | - | não | target space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy system-skills list`

```text
agentfy system-skills list [flags]
```

List built-in system skills and their sync status

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--global` | - | `bool` | `false` | não | inspect global system skills |
| `--space` | - | `string` | - | não | inspect system skills for the given space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy system-skills settings`

```text
agentfy system-skills settings [flags]
```

Show or update system skills repository and auto-update settings

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--auto-update` | - | `bool` | `true` | não | automatically apply repository updates when detected |
| `--check-hours` | - | `int` | `6` | não | hours between automatic update checks |
| `--source` | - | `string` | - | não | repository source (owner/repo, https:// URL, or local path) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy system-skills show`

```text
agentfy system-skills show <name> [flags]
```

Show metadata and Markdown content of one built-in system skill

**Argumentos posicionais:** `<name>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy system-skills sync`

```text
agentfy system-skills sync [flags]
```

Synchronize built-in system skills offline into the selected scope

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--global` | - | `bool` | `false` | não | synchronize global system skills |
| `--space` | - | `string` | - | não | synchronize system skills in the given space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

