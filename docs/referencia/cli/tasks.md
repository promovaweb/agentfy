# CLI: `tasks`

[Voltar ao índice do CLI](README.md)

Manage tasks: what to do, in which space, and who answers for it

Sinônimos do grupo: `automations`.

Commands neste namespace: **47** (**40** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy tasks` | Manage tasks: what to do, in which space, and who answers for it |
| `agentfy tasks adjust` | Ask the agent for an adjustment and return the task to running |
| `agentfy tasks agents` | Choose and command the agents that work together on a task or on a step |
| `agentfy tasks agents run` | Make one agent work, again or for the first time, while the others go on |
| `agentfy tasks agents set` | Choose who works on a task or on a step, from the next round on |
| `agentfy tasks agents skip` | Go on without an agent that failed |
| `agentfy tasks agents stop` | Ask one agent to stop, while the others go on |
| `agentfy tasks archive` | Take a task out of the lists; nothing is erased |
| `agentfy tasks assignees` | List who may answer for a task of a space |
| `agentfy tasks board` | Show the tasks in columns, one for each state |
| `agentfy tasks comments` | Read and post team or agent comments on a task |
| `agentfy tasks comments add` | Add a person or agent comment to a task |
| `agentfy tasks comments list` | List comments of a task in chronological order |
| `agentfy tasks comments read` | Mark comments of a task as read for the current user |
| `agentfy tasks complete` | Mark a task as done |
| `agentfy tasks create` | Create a task and, with --run, make its agent start |
| `agentfy tasks duplicate` | Create an idle task with the same content |
| `agentfy tasks edit` | Change only what the options say |
| `agentfy tasks files` | See which files the agents changed in a task |
| `agentfy tasks files diff` | Show what changed inside a file |
| `agentfy tasks files list` | List the changed files; the ones with passwords or keys show only the name |
| `agentfy tasks layout` | Show or change how one user sees the screen of a task |
| `agentfy tasks layout get` | Show the layout of a task |
| `agentfy tasks layout set` | Change the layout of a task; the other users keep theirs |
| `agentfy tasks list` | List the tasks the user may see, the last changed first |
| `agentfy tasks log` | Inspect, export and resume the local log file of a task |
| `agentfy tasks log export` | Export a task log as jsonl or markdown |
| `agentfy tasks log resume` | Resume an interrupted task from its saved log file |
| `agentfy tasks log show` | Show recorded events of a task log |
| `agentfy tasks move` | Move a stopped task to another stopped state and record the change |
| `agentfy tasks reopen` | Put a done or review task back to idle |
| `agentfy tasks restore` | Put an archived task back in the lists |
| `agentfy tasks run` | Make the agent of a task work on it |
| `agentfy tasks schedule` | Make a task run by itself, once or again and again |
| `agentfy tasks schedule list` | List the scheduled tasks, the next to run first |
| `agentfy tasks schedule pause` | Turn a repetition off and keep its rule |
| `agentfy tasks schedule preview` | Show when a rule would run, without saving anything |
| `agentfy tasks schedule remove` | Take a task off the agenda; its history stays |
| `agentfy tasks schedule resume` | Turn a repetition on again |
| `agentfy tasks schedule run-now` | Run a scheduled task before its hour |
| `agentfy tasks schedule set` | Schedule a task, or change when it runs |
| `agentfy tasks schedule show` | Show when a task runs and what happened the last times |
| `agentfy tasks show` | Show one task with the whole request |
| `agentfy tasks similar` | Find the tasks that ask for the same thing, or almost, before you create one |
| `agentfy tasks stop` | Ask the agent of a task to stop; its terminal stays open |
| `agentfy tasks tags` | List the tags in use and how many tasks have each one |
| `agentfy tasks usage` | Show what each agent of a task used and how long it worked |

## `agentfy tasks`

```text
agentfy tasks [flags]
```

**Sinônimos:** `automations`

Manage tasks: what to do, in which space, and who answers for it

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks adjust`

```text
agentfy tasks adjust <id> --text <text> [flags]
```

Ask the agent for an adjustment and return the task to running

**Argumentos posicionais:** `<id> --text <text>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `stringArray` | `[]` | não | with several agents, who gets it, by id or handle; everybody without it |
| `--text` | - | `string` | - | sim | what needs to be adjusted |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks agents`

```text
agentfy tasks agents [flags]
```

Choose and command the agents that work together on a task or on a step

Choose and command the agents that work together on a task or, with --step, on a step.

They work at the same time, each one in its terminal and all of them in the same folder. An <agent> is its id or its handle, as marina or @marina.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--step` | - | `string` | - | não | a step of the task, by id or number |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks agents run`

```text
agentfy tasks agents run <task> <agent> [flags]
```

Make one agent work, again or for the first time, while the others go on

**Argumentos posicionais:** `<task> <agent>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--step` | - | `string` | - | não | a step of the task, by id or number |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks agents set`

```text
agentfy tasks agents set <task> (--agent <agent>[=<part>]... | --inherit) [flags]
```

Choose who works on a task or on a step, from the next round on

Replace the agents of a task or of a step, up to 5. The first one coordinates a task with steps.
Who is at work goes on: the list counts from the next round, and tasks agents run brings somebody in now.

  agentfy tasks agents set <task> --agent "marina=the texts" --agent davi

**Argumentos posicionais:** `<task> (--agent <agent>[=<part>]... | --inherit)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `stringArray` | `[]` | não | an agent and, after =, what it does in this work; repeat for each one |
| `--inherit` | - | `bool` | `false` | não | with --step, use the agents of the task again |
| `--revision` | - | `int64` | `0` | não | refuse the change when the task is no longer at this revision |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--step` | - | `string` | - | não | a step of the task, by id or number |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks agents skip`

```text
agentfy tasks agents skip <task> <agent> [flags]
```

Go on without an agent that failed

**Argumentos posicionais:** `<task> <agent>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--step` | - | `string` | - | não | a step of the task, by id or number |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks agents stop`

```text
agentfy tasks agents stop <task> <agent> [flags]
```

Ask one agent to stop, while the others go on

**Argumentos posicionais:** `<task> <agent>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--force` | - | `bool` | `false` | não | close the terminal of an agent that does not stop |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--step` | - | `string` | - | não | a step of the task, by id or number |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks archive`

```text
agentfy tasks archive <id> [flags]
```

Take a task out of the lists; nothing is erased

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks assignees`

```text
agentfy tasks assignees --space <id> [flags]
```

List who may answer for a task of a space

**Argumentos posicionais:** `--space <id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | sim | id of the space |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks board`

```text
agentfy tasks board [flags]
```

Show the tasks in columns, one for each state

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--column` | - | `string` | - | não | only this column: idle, scheduled, running, question, review or done |
| `--cursor` | - | `string` | - | não | nextCursor of the column, together with --column |
| `--space` | - | `string` | - | não | only the tasks of this space, by id |
| `--tab` | - | `string` | `all` | não | all, mine, need or today |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks comments`

```text
agentfy tasks comments [flags]
```

Read and post team or agent comments on a task

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks comments add`

```text
agentfy tasks comments add <task-id> --text <text> [flags]
```

Add a person or agent comment to a task

**Argumentos posicionais:** `<task-id> --text <text>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `string` | - | não | agent identifier when posting as an agent |
| `--run` | - | `string` | - | não | optional run identifier associated with the comment |
| `--text` | - | `string` | - | não | comment text (up to 8000 characters) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks comments list`

```text
agentfy tasks comments list <task-id> [flags]
```

List comments of a task in chronological order

**Argumentos posicionais:** `<task-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--after` | - | `string` | - | não | only comments after this comment id |
| `--limit` | - | `int` | `100` | não | maximum comments to return (1..200) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks comments read`

```text
agentfy tasks comments read <task-id> [flags]
```

Mark comments of a task as read for the current user

**Argumentos posicionais:** `<task-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--last` | - | `string` | - | não | mark read up to this comment id (latest when empty) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks complete`

```text
agentfy tasks complete <id> [flags]
```

Mark a task as done

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks create`

```text
agentfy tasks create --space <id> (--text <text> | --text-file <path> | --text-stdin | --steps-file <path>) [flags]
```

Create a task and, with --run, make its agent start

**Argumentos posicionais:** `--space <id> (--text <text> | --text-file <path> | --text-stdin | --steps-file <path>)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--artifact` | - | `string` | - | não | ask for a page with the result, of this kind: report, panel, compare, slides, checklist, tool, gallery, email, social, document, print, cards, table, timeline or page |
| `--artifact-text` | - | `string` | - | não | what the page of --artifact shows; the result of the task when empty |
| `--assignee` | - | `string` | - | não | who answers for the task, by id or username, or me |
| `--collaborator` | - | `string` | - | não | who does the task, by id or handle, see: collaborators list |
| `--effort` | - | `string` | - | não | quick, normal or high |
| `--fresh` | - | `bool` | `false` | não | tell the agent to start from zero, without looking at what other tasks did; --fresh=false turns it off, and a new task follows the space when absent |
| `--intelligence` | - | `string` | - | não | fast, balanced or capable |
| `--model` | - | `string` | - | não | model of a registered program, see: programs show; the ready programs ignore it |
| `--own-folder` | - | `bool` | `true` | não | obsolete and ignored: every task has its own folder |
| `--program` | - | `string` | - | não | AI program, see: programs list |
| `--run` | - | `bool` | `false` | não | run the task right away, as tasks run does |
| `--space` | - | `string` | - | sim | id of the space where the work happens |
| `--steps-file` | - | `string` | - | não | JSON file with the steps of the task, or - to read stdin; see: steps set --help |
| `--tag` | - | `stringSlice` | `[]` | não | tag, repeated or separated by commas; on edit it replaces all of them, and "" removes them |
| `--text` | - | `string` | - | não | the request |
| `--text-file` | - | `string` | - | não | file with the request |
| `--text-stdin` | - | `bool` | `false` | não | read the request from stdin |
| `--title` | - | `string` | - | não | title; the first sentence of the request when empty |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks duplicate`

```text
agentfy tasks duplicate <id> [flags]
```

Create an idle task with the same content

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks edit`

```text
agentfy tasks edit <id> [flags]
```

**Sinônimos:** `update`

Change only what the options say

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--assignee` | - | `string` | - | não | who answers for the task, by id or username, or me |
| `--auto-agent` | - | `bool` | `false` | não | leave the choice of the program to the system again |
| `--collaborator` | - | `string` | - | não | who does the task, by id or handle, see: collaborators list |
| `--effort` | - | `string` | - | não | quick, normal or high |
| `--fresh` | - | `bool` | `false` | não | tell the agent to start from zero, without looking at what other tasks did; --fresh=false turns it off, and a new task follows the space when absent |
| `--intelligence` | - | `string` | - | não | fast, balanced or capable |
| `--model` | - | `string` | - | não | model of a registered program, see: programs show; the ready programs ignore it |
| `--program` | - | `string` | - | não | AI program, see: programs list |
| `--revision` | - | `int64` | `0` | não | refuse the change when the task is no longer at this revision |
| `--tag` | - | `stringSlice` | `[]` | não | tag, repeated or separated by commas; on edit it replaces all of them, and "" removes them |
| `--text` | - | `string` | - | não | the request |
| `--text-file` | - | `string` | - | não | file with the request |
| `--text-stdin` | - | `bool` | `false` | não | read the request from stdin |
| `--title` | - | `string` | - | não | title; the first sentence of the request when empty |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks files`

```text
agentfy tasks files [flags]
```

See which files the agents changed in a task

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks files diff`

```text
agentfy tasks files diff <task-id> --path <path> [flags]
```

Show what changed inside a file

**Argumentos posicionais:** `<task-id> --path <path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--path` | - | `string` | - | sim | path of the file, relative to the folder of the space |
| `--run` | - | `string` | - | não | what this run changed, by id, instead of the last one |
| `--step` | - | `string` | - | não | what this step changed, by id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks files list`

```text
agentfy tasks files list <task-id> [flags]
```

List the changed files; the ones with passwords or keys show only the name

**Argumentos posicionais:** `<task-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--run` | - | `string` | - | não | only what this run changed, by id |
| `--step` | - | `string` | - | não | only what this step changed, by id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks layout`

```text
agentfy tasks layout [flags]
```

Show or change how one user sees the screen of a task

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks layout get`

```text
agentfy tasks layout get <task-id> [flags]
```

Show the layout of a task

**Argumentos posicionais:** `<task-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks layout set`

```text
agentfy tasks layout set <task-id> <stack|side|solo|files|steps|artifacts> [flags]
```

Change the layout of a task; the other users keep theirs

**Argumentos posicionais:** `<task-id> <stack|side|solo|files|steps|artifacts>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks list`

```text
agentfy tasks list [flags]
```

List the tasks the user may see, the last changed first

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--archived` | - | `bool` | `false` | não | list the archived tasks instead of the others |
| `--assignee` | - | `string` | - | não | only the tasks of this user, by id or username, or me |
| `--collaborator` | - | `string` | - | não | only the tasks of this collaborator, by id or handle |
| `--cursor` | - | `string` | - | não | nextCursor of the previous page |
| `--limit` | - | `int` | `100` | não | tasks per page, up to 200 |
| `--query` | - | `string` | - | não | part of the title |
| `--space` | - | `string` | - | não | only the tasks of this space, by id |
| `--status` | - | `stringSlice` | `[]` | não | only these states: idle, scheduled, running, question, review, done |
| `--tag` | - | `string` | - | não | only the tasks with this tag |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks log`

```text
agentfy tasks log [flags]
```

Inspect, export and resume the local log file of a task

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks log export`

```text
agentfy tasks log export <task-id> [flags]
```

Export a task log as jsonl or markdown

**Argumentos posicionais:** `<task-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--format` | - | `string` | `markdown` | não | export format: jsonl or markdown |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks log resume`

```text
agentfy tasks log resume <task-id> [flags]
```

Resume an interrupted task from its saved log file

**Argumentos posicionais:** `<task-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks log show`

```text
agentfy tasks log show <task-id> [flags]
```

Show recorded events of a task log

**Argumentos posicionais:** `<task-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--after` | - | `int` | `0` | não | return only events with seq greater than this value |
| `--tail` | - | `int` | `100` | não | number of trailing events (1..1000) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks move`

```text
agentfy tasks move <id> --status <idle|review|done> [flags]
```

Move a stopped task to another stopped state and record the change

**Argumentos posicionais:** `<id> --status <idle|review|done>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--status` | - | `string` | - | sim | target state: idle, review or done |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks reopen`

```text
agentfy tasks reopen <id> [flags]
```

Put a done or review task back to idle

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks restore`

```text
agentfy tasks restore <id> [flags]
```

Put an archived task back in the lists

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks run`

```text
agentfy tasks run <id> [flags]
```

Make the agent of a task work on it

Open the program of the task in a new tab of its space and hand over the request.
With --wait, stay until the agent ends (exit 0) or asks something (exit 1). Ctrl+C stops the waiting, not the agent.

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--timeout` | - | `duration` | `0s` | não | with --wait, give up waiting after this time, such as 90s or 30m; the agent goes on |
| `--wait` | - | `bool` | `false` | não | stay until the agent ends or asks something |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks schedule`

```text
agentfy tasks schedule [flags]
```

Make a task run by itself, once or again and again

Make a task run by itself, once or again and again.
The tasks run while "agentfy serve" is open.

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks schedule list`

```text
agentfy tasks schedule list [flags]
```

List the scheduled tasks, the next to run first

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | only the tasks of this space, by id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks schedule pause`

```text
agentfy tasks schedule pause <id> [flags]
```

Turn a repetition off and keep its rule

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks schedule preview`

```text
agentfy tasks schedule preview (--at <moment> | --daily <HH:MM> | --weekdays <days> | --monthly <day> | --cron <expression>) [flags]
```

Show when a rule would run, without saving anything

**Argumentos posicionais:** `(--at <moment> | --daily <HH:MM> | --weekdays <days> | --monthly <day> | --cron <expression>)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--at` | - | `string` | - | não | run once: "2026-12-24 08:00" in --timezone, or a time with its offset (RFC 3339) |
| `--count` | - | `int` | `5` | não | how many runs to show, from 1 to 200 |
| `--cron` | - | `string` | - | não | run by five fields: minute, hour, day of the month, month, day of the week, such as "0 8 * * 1-5" |
| `--daily` | - | `string` | - | não | run every day at HH:MM |
| `--duration` | - | `int` | `0` | não | planned minutes in the calendar, from 15 to 480 |
| `--mode` | - | `string` | - | não | what each run uses: accumulate (the same task) or new (a copy with the date in the title) |
| `--monthly` | - | `string` | - | não | run every month on this day, from 1 to 28, or last, with --time |
| `--skip` | - | `stringSlice` | `[]` | não | days without a run, as YYYY-MM-DD; an empty value clears them |
| `--time` | - | `string` | - | não | HH:MM of --weekdays and --monthly |
| `--timezone` | - | `string` | - | não | IANA name, such as America/Sao_Paulo; the one of this machine when empty |
| `--weekdays` | - | `string` | - | não | run on these days, with --time: mon,wed or 1,3; 0 is Sunday |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks schedule remove`

```text
agentfy tasks schedule remove <id> [flags]
```

Take a task off the agenda; its history stays

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks schedule resume`

```text
agentfy tasks schedule resume <id> [flags]
```

Turn a repetition on again

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks schedule run-now`

```text
agentfy tasks schedule run-now <id> [flags]
```

Run a scheduled task before its hour

Run a scheduled task before its hour. A single run leaves the agenda; a repetition goes on as it was.

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks schedule set`

```text
agentfy tasks schedule set <id> (--at <moment> | --daily <HH:MM> | --weekdays <days> | --monthly <day> | --cron <expression>) [flags]
```

Schedule a task, or change when it runs

**Argumentos posicionais:** `<id> (--at <moment> | --daily <HH:MM> | --weekdays <days> | --monthly <day> | --cron <expression>)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--at` | - | `string` | - | não | run once: "2026-12-24 08:00" in --timezone, or a time with its offset (RFC 3339) |
| `--cron` | - | `string` | - | não | run by five fields: minute, hour, day of the month, month, day of the week, such as "0 8 * * 1-5" |
| `--daily` | - | `string` | - | não | run every day at HH:MM |
| `--duration` | - | `int` | `0` | não | planned minutes in the calendar, from 15 to 480 |
| `--mode` | - | `string` | - | não | what each run uses: accumulate (the same task) or new (a copy with the date in the title) |
| `--monthly` | - | `string` | - | não | run every month on this day, from 1 to 28, or last, with --time |
| `--skip` | - | `stringSlice` | `[]` | não | days without a run, as YYYY-MM-DD; an empty value clears them |
| `--time` | - | `string` | - | não | HH:MM of --weekdays and --monthly |
| `--timezone` | - | `string` | - | não | IANA name, such as America/Sao_Paulo; the one of this machine when empty |
| `--weekdays` | - | `string` | - | não | run on these days, with --time: mon,wed or 1,3; 0 is Sunday |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks schedule show`

```text
agentfy tasks schedule show <id> [flags]
```

Show when a task runs and what happened the last times

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks show`

```text
agentfy tasks show <id> [flags]
```

Show one task with the whole request

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks similar`

```text
agentfy tasks similar --space <id> (--title <title> | --text <text> | --text-file <path> | --text-stdin) [flags]
```

Find the tasks that ask for the same thing, or almost, before you create one

**Argumentos posicionais:** `--space <id> (--title <title> | --text <text> | --text-file <path> | --text-stdin)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | sim | id of the space where to look |
| `--text` | - | `string` | - | não | the request |
| `--text-file` | - | `string` | - | não | file with the request |
| `--text-stdin` | - | `bool` | `false` | não | read the request from stdin |
| `--title` | - | `string` | - | não | title of the new task |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks stop`

```text
agentfy tasks stop <id> [flags]
```

Ask the agent of a task to stop; its terminal stays open

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--force` | - | `bool` | `false` | não | close the terminal of an agent that does not stop |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks tags`

```text
agentfy tasks tags [flags]
```

List the tags in use and how many tasks have each one

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | only the tags of this space, by id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy tasks usage`

```text
agentfy tasks usage <task> [flags]
```

Show what each agent of a task used and how long it worked

**Argumentos posicionais:** `<task>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

