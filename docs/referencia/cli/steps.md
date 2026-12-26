# CLI: `steps`

[Voltar ao índice do CLI](README.md)

Divide a task in steps that agents do one after the other

Commands neste namespace: **11** (**10** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy steps` | Divide a task in steps that agents do one after the other |
| `agentfy steps adjust` | Give a step that waits for you back to its agent, saying what to change |
| `agentfy steps approve` | Accept a step that waits for you, and go on |
| `agentfy steps check` | Accept a step that ended, or give it back (for the agent that coordinates) |
| `agentfy steps continue` | Wake the agent that coordinates, after it stopped halfway |
| `agentfy steps list` | List the steps of a task with their requests |
| `agentfy steps rerun` | Do a step again; the ones after it go back to the queue |
| `agentfy steps runs` | List each time that an agent worked on a step, the oldest first |
| `agentfy steps set` | Replace the steps that did not run yet |
| `agentfy steps skip` | Leave a step out, stopping its agent |
| `agentfy steps start` | Open the agent of the next step (for the agent that coordinates) |

## `agentfy steps`

```text
agentfy steps [flags]
```

Divide a task in steps that agents do one after the other

Divide a task in steps that agents do one after the other.

A <step> is its id or its number. The agent that coordinates the task uses start and check; the other commands that change something are for people.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy steps adjust`

```text
agentfy steps adjust <task> <step> (--text <text> | --text-stdin) [flags]
```

Give a step that waits for you back to its agent, saying what to change

**Argumentos posicionais:** `<task> <step> (--text <text> | --text-stdin)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--text` | - | `string` | - | não | the text, up to 4000 characters |
| `--text-stdin` | - | `bool` | `false` | não | read the text from stdin |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy steps approve`

```text
agentfy steps approve <task> <step> [flags]
```

Accept a step that waits for you, and go on

**Argumentos posicionais:** `<task> <step>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy steps check`

```text
agentfy steps check <task> <step> --run <id> (--ok | --redo) (--text <text> | --text-stdin) [flags]
```

Accept a step that ended, or give it back (for the agent that coordinates)

With --ok, the text is a summary of what is ready. With --redo, it is what is missing, and goes to the agent of the step.

**Argumentos posicionais:** `<task> <step> --run <id> (--ok | --redo) (--text <text> | --text-stdin)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--ok` | - | `bool` | `false` | não | the step does what was asked |
| `--redo` | - | `bool` | `false` | não | something is missing |
| `--run` | - | `string` | - | sim | id of the run that you coordinate |
| `--text` | - | `string` | - | não | the text, up to 4000 characters |
| `--text-stdin` | - | `bool` | `false` | não | read the text from stdin |
| `--to` | - | `stringArray` | `[]` | não | with --redo and several agents, who does it again, by id or handle; everybody without it |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy steps continue`

```text
agentfy steps continue <task> [flags]
```

Wake the agent that coordinates, after it stopped halfway

**Argumentos posicionais:** `<task>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy steps list`

```text
agentfy steps list <task> [flags]
```

List the steps of a task with their requests

**Argumentos posicionais:** `<task>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy steps rerun`

```text
agentfy steps rerun <task> <step> [flags]
```

Do a step again; the ones after it go back to the queue

**Argumentos posicionais:** `<task> <step>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy steps runs`

```text
agentfy steps runs <task> <step> [flags]
```

List each time that an agent worked on a step, the oldest first

**Argumentos posicionais:** `<task> <step>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy steps set`

```text
agentfy steps set <task> --file <path> [flags]
```

Replace the steps that did not run yet

Replace the steps that did not run yet, also while the task runs.

The file is a JSON list, such as [{"title":"Write","body":"Write the text"},{"body":"Review it","review":true,"agent":{"program":"codex"}}].
A step that exists keeps its id. A single step makes a plain task again.

**Argumentos posicionais:** `<task> --file <path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--file` | - | `string` | - | sim | JSON file with the steps, or - to read stdin |
| `--revision` | - | `int64` | `0` | não | refuse the change when the task is no longer at this revision |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy steps skip`

```text
agentfy steps skip <task> <step> [flags]
```

Leave a step out, stopping its agent

**Argumentos posicionais:** `<task> <step>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy steps start`

```text
agentfy steps start <task> --run <id> [flags]
```

Open the agent of the next step (for the agent that coordinates)

**Argumentos posicionais:** `<task> --run <id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--run` | - | `string` | - | sim | id of the run that you coordinate |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

