# CLI: `kits`

[Voltar ao índice do CLI](README.md)

Manage reference kits of space files

Commands neste namespace: **9** (**8** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy kits` | Manage reference kits of space files |
| `agentfy kits assign` | Set the reference kits and loose space files of a task |
| `agentfy kits create` | Create a reference kit in a space |
| `agentfy kits delete` | Delete a reference kit without removing files on disk |
| `agentfy kits duplicate` | Duplicate a reference kit |
| `agentfy kits list` | List reference kits in a space |
| `agentfy kits preview` | Show the prompt preview with reference files for a task |
| `agentfy kits show` | Show a reference kit with its files and tasks |
| `agentfy kits update` | Update a reference kit |

## `agentfy kits`

```text
agentfy kits [flags]
```

Manage reference kits of space files

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy kits assign`

```text
agentfy kits assign <task-id> [--kit <kit-id>...] [--file <path>...] [flags]
```

Set the reference kits and loose space files of a task

**Argumentos posicionais:** `<task-id> [--kit <kit-id>...] [--file <path>...]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--file` | - | `stringArray` | `[]` | não | loose relative file path in the space (repeatable) |
| `--kit` | - | `stringArray` | `[]` | não | kit id to associate with the task (repeatable) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy kits create`

```text
agentfy kits create --space <space-id> --name <name> --file <path>... [flags]
```

Create a reference kit in a space

**Argumentos posicionais:** `--space <space-id> --name <name> --file <path>...`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--description` | - | `string` | - | não | kit description |
| `--file` | - | `stringArray` | `[]` | não | relative file path inside the space (repeatable) |
| `--name` | - | `string` | - | sim | kit name |
| `--space` | - | `string` | - | sim | space id |
| `--tone` | - | `string` | - | não | icon tone |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy kits delete`

```text
agentfy kits delete <kit-id> [flags]
```

Delete a reference kit without removing files on disk

**Argumentos posicionais:** `<kit-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy kits duplicate`

```text
agentfy kits duplicate <kit-id> [flags]
```

Duplicate a reference kit

**Argumentos posicionais:** `<kit-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy kits list`

```text
agentfy kits list --space <space-id> [flags]
```

List reference kits in a space

**Argumentos posicionais:** `--space <space-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | sim | space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy kits preview`

```text
agentfy kits preview <task-id> [flags]
```

Show the prompt preview with reference files for a task

**Argumentos posicionais:** `<task-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy kits show`

```text
agentfy kits show <kit-id> [flags]
```

Show a reference kit with its files and tasks

**Argumentos posicionais:** `<kit-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy kits update`

```text
agentfy kits update <kit-id> [flags]
```

Update a reference kit

**Argumentos posicionais:** `<kit-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--description` | - | `string` | - | não | kit description |
| `--file` | - | `stringArray` | `[]` | não | replace kit files with these relative paths (repeatable) |
| `--name` | - | `string` | - | não | kit name |
| `--tone` | - | `string` | - | não | icon tone |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

