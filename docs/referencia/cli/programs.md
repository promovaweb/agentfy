# CLI: `programs`

[Voltar ao índice do CLI](README.md)

Manage the AI programs that may work on a task

Commands neste namespace: **7** (**6** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy programs` | Manage the AI programs that may work on a task |
| `agentfy programs add` | Register a program; Agentfy will run its command on this machine |
| `agentfy programs list` | List the programs, their models and whether each one is installed |
| `agentfy programs preview` | Show the command that Agentfy would run, without saving or running it |
| `agentfy programs remove` | Take a program out of the catalog; the tasks that used it keep its name |
| `agentfy programs show` | Show one program, also one that left the catalog |
| `agentfy programs update` | Change only what the options say; an open run keeps its command |

## `agentfy programs`

```text
agentfy programs [flags]
```

Manage the AI programs that may work on a task

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy programs add`

```text
agentfy programs add --label <name> --command <command> [flags]
```

Register a program; Agentfy will run its command on this machine

**Argumentos posicionais:** `--label <name> --command <command>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--command` | - | `string` | - | sim | command that opens the program ready to work; no shell reads it |
| `--delivery` | - | `string` | - | não | how the request arrives: typed, argument or file (default typed) |
| `--description` | - | `string` | - | não | what the program is good for |
| `--effort` | - | `stringSlice` | `[]` | não | level that the program accepts: low, medium, high or max; "" removes them on update |
| `--effort-flag` | - | `string` | - | não | option of the effort, with {effort} |
| `--label` | - | `string` | - | sim | name, as the tasks show it |
| `--model` | - | `stringSlice` | `[]` | não | model, repeated or separated by commas; the first one is the default, and "" removes them on update |
| `--model-flag` | - | `string` | - | não | option of the model, with {model} |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy programs list`

```text
agentfy programs list [flags]
```

List the programs, their models and whether each one is installed

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy programs preview`

```text
agentfy programs preview --command <command> [flags]
```

Show the command that Agentfy would run, without saving or running it

**Argumentos posicionais:** `--command <command>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--command` | - | `string` | - | sim | command that opens the program ready to work; no shell reads it |
| `--delivery` | - | `string` | - | não | how the request arrives: typed, argument or file (default typed) |
| `--description` | - | `string` | - | não | what the program is good for |
| `--effort` | - | `stringSlice` | `[]` | não | level that the program accepts: low, medium, high or max; "" removes them on update |
| `--effort-flag` | - | `string` | - | não | option of the effort, with {effort} |
| `--label` | - | `string` | - | não | name, as the tasks show it |
| `--model` | - | `stringSlice` | `[]` | não | model, repeated or separated by commas; the first one is the default, and "" removes them on update |
| `--model-flag` | - | `string` | - | não | option of the model, with {model} |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy programs remove`

```text
agentfy programs remove <id> [flags]
```

Take a program out of the catalog; the tasks that used it keep its name

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--yes` | - | `bool` | `false` | não | do not ask for confirmation |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy programs show`

```text
agentfy programs show <id> [flags]
```

Show one program, also one that left the catalog

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy programs update`

```text
agentfy programs update <id> [flags]
```

Change only what the options say; an open run keeps its command

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--command` | - | `string` | - | não | command that opens the program ready to work; no shell reads it |
| `--delivery` | - | `string` | - | não | how the request arrives: typed, argument or file (default typed) |
| `--description` | - | `string` | - | não | what the program is good for |
| `--effort` | - | `stringSlice` | `[]` | não | level that the program accepts: low, medium, high or max; "" removes them on update |
| `--effort-flag` | - | `string` | - | não | option of the effort, with {effort} |
| `--label` | - | `string` | - | não | name, as the tasks show it |
| `--model` | - | `stringSlice` | `[]` | não | model, repeated or separated by commas; the first one is the default, and "" removes them on update |
| `--model-flag` | - | `string` | - | não | option of the model, with {model} |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

