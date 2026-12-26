# CLI: `spaces`

[Voltar ao índice do CLI](README.md)

Manage spaces: a name, a root folder and who may use it

Commands neste namespace: **11** (**10** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy spaces` | Manage spaces: a name, a root folder and who may use it |
| `agentfy spaces archive` | Take a space out of use, keeping its folder, terminals and members |
| `agentfy spaces create` | Register a space, creating its root folder when missing |
| `agentfy spaces folder` | Create again the root folder that is gone from the disk |
| `agentfy spaces knowledge` | Show the path, file count and size of a space's knowledge folder |
| `agentfy spaces list` | List the spaces the user may see |
| `agentfy spaces members` | List the members of a space, or replace them with --set |
| `agentfy spaces open` | Open a terminal in Herdr, in the root folder of the space |
| `agentfy spaces restore` | Put an archived space back in use |
| `agentfy spaces show` | Show one space |
| `agentfy spaces update` | Change the name, the root folder or how new tasks start; the old folder stays as it is |

## `agentfy spaces`

```text
agentfy spaces [flags]
```

Manage spaces: a name, a root folder and who may use it

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy spaces archive`

```text
agentfy spaces archive <id> [flags]
```

Take a space out of use, keeping its folder, terminals and members

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy spaces create`

```text
agentfy spaces create --name <name> --path <folder> [flags]
```

Register a space, creating its root folder when missing

**Argumentos posicionais:** `--name <name> --path <folder>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--herdr-space` | - | `string` | - | não | id of a space open in Herdr to adopt |
| `--name` | - | `string` | - | sim | name of the space |
| `--path` | - | `string` | - | sim | absolute path of the root folder |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy spaces folder`

```text
agentfy spaces folder <id> [flags]
```

Create again the root folder that is gone from the disk

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy spaces knowledge`

```text
agentfy spaces knowledge <id> [flags]
```

Show the path, file count and size of a space's knowledge folder

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy spaces list`

```text
agentfy spaces list [flags]
```

List the spaces the user may see

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--archived` | - | `bool` | `false` | não | list the archived spaces instead of the active ones |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy spaces members`

```text
agentfy spaces members <id> [flags]
```

List the members of a space, or replace them with --set

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--set` | - | `stringSlice` | `[]` | não | all the members, by id or username, separated by commas; "" removes everybody |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy spaces open`

```text
agentfy spaces open <id> [flags]
```

Open a terminal in Herdr, in the root folder of the space

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy spaces restore`

```text
agentfy spaces restore <id> [flags]
```

Put an archived space back in use

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy spaces show`

```text
agentfy spaces show <id> [flags]
```

Show one space

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy spaces update`

```text
agentfy spaces update <id> [flags]
```

Change the name, the root folder or how new tasks start; the old folder stays as it is

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--fresh-tasks` | - | `bool` | `false` | não | make new tasks start from zero, without looking at what other tasks did: --fresh-tasks=true or --fresh-tasks=false |
| `--name` | - | `string` | - | não | new name |
| `--path` | - | `string` | - | não | absolute path of the new root folder |
| `--task-folders` | - | `bool` | `false` | não | obsolete and ignored: every task has its own folder |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

