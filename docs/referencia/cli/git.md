# CLI: `git`

[Voltar ao índice do CLI](README.md)

Keep versions of a space folder with Git, without talking to a remote

Commands neste namespace: **10** (**9** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy git` | Keep versions of a space folder with Git, without talking to a remote |
| `agentfy git branch` | Create a branch from the current version and go to it |
| `agentfy git branches` | List the local branches |
| `agentfy git commit` | Save a version with the chosen files |
| `agentfy git diff` | Show a changed file before and after |
| `agentfy git log` | List the versions of the current branch, 30 at a time |
| `agentfy git show` | Show a version and its files |
| `agentfy git start` | Turn the versions on in a folder without Git and save the first one |
| `agentfy git status` | Show the state of the folder and what changed since the last version |
| `agentfy git switch` | Put the files of another branch in the folder |

## `agentfy git`

```text
agentfy git [flags]
```

Keep versions of a space folder with Git, without talking to a remote

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy git branch`

```text
agentfy git branch <space> <name> [flags]
```

Create a branch from the current version and go to it

**Argumentos posicionais:** `<space> <name>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy git branches`

```text
agentfy git branches <space> [flags]
```

List the local branches

**Argumentos posicionais:** `<space>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy git commit`

```text
agentfy git commit <space> [flags]
```

Save a version with the chosen files

**Argumentos posicionais:** `<space>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--all` | - | `bool` | `false` | não | save everything that changed and can be saved |
| `--file` | - | `stringArray` | `[]` | não | file to save, as <file>=<mark> with the mark of git status --json; repeat it for more |
| `--message` | - | `string` | - | não | summary of the version |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy git diff`

```text
agentfy git diff <space> <file> [flags]
```

Show a changed file before and after

**Argumentos posicionais:** `<space> <file>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--version` | - | `string` | - | não | full code of a version, compared with the one before it |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy git log`

```text
agentfy git log <space> [flags]
```

List the versions of the current branch, 30 at a time

**Argumentos posicionais:** `<space>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--before` | - | `string` | - | não | show the versions before this code |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy git show`

```text
agentfy git show <space> <version> [flags]
```

Show a version and its files

**Argumentos posicionais:** `<space> <version>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy git start`

```text
agentfy git start <space> [flags]
```

Turn the versions on in a folder without Git and save the first one

**Argumentos posicionais:** `<space>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--yes` | - | `bool` | `false` | não | turn the versions on without asking |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy git status`

```text
agentfy git status <space> [flags]
```

Show the state of the folder and what changed since the last version

**Argumentos posicionais:** `<space>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy git switch`

```text
agentfy git switch <space> <name> [flags]
```

Put the files of another branch in the folder

**Argumentos posicionais:** `<space> <name>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--yes` | - | `bool` | `false` | não | switch without asking |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

