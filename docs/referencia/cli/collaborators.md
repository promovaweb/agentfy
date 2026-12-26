# CLI: `collaborators`

[Voltar ao índice do CLI](README.md)

Manage the team of agents: who they are, how they work and what they remember

Sinônimos do grupo: `agents`.

Commands neste namespace: **24** (**21** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy collaborators` | Manage the team of agents: who they are, how they work and what they remember |
| `agentfy collaborators brief` | Show the instructions that the agent receives in a space, or that it received in a run |
| `agentfy collaborators coach` | Start a guided conversation task to create or adjust a collaborator |
| `agentfy collaborators create` | Hire a collaborator from a ready job, from a JSON file with the fields, or both |
| `agentfy collaborators duplicate` | Hire somebody with the same file, without the notes |
| `agentfy collaborators export` | Write the file of a collaborator, to import on another installation |
| `agentfy collaborators import` | Hire from a file of collaborators export, or use - / --stdin to read stdin |
| `agentfy collaborators limit` | See and change how many agents work at the same time in this server |
| `agentfy collaborators limit set` | Change the limit; who is at work goes on (owners and administrators) |
| `agentfy collaborators limit show` | Show the limit, who works and who waits, and the memory of the computer |
| `agentfy collaborators list` | List the collaborators that you may see |
| `agentfy collaborators notes` | Manage what a collaborator remembers between tasks |
| `agentfy collaborators notes add` | Save a note; an agent writes only in its own file and in the space of its task |
| `agentfy collaborators notes list` | List the notes that you may see, the newest first |
| `agentfy collaborators notes remove` | Erase a note |
| `agentfy collaborators notes update` | Change the text of a note |
| `agentfy collaborators openings` | List the jobs ready to hire for |
| `agentfy collaborators performance` | Show what a collaborator finished in the spaces that you see |
| `agentfy collaborators remove` | Take a collaborator off the team; its file and notes are erased |
| `agentfy collaborators schema` | Print the JSON Schema (draft 2020-12) for collaborator files |
| `agentfy collaborators show` | Show the whole file of a collaborator |
| `agentfy collaborators status` | Send a collaborator away, archive it or bring it back; what it is doing goes on |
| `agentfy collaborators talk` | Send a message; the conversation is a task, and --task goes on with one |
| `agentfy collaborators update` | Change only the fields in a JSON file |

## `agentfy collaborators`

```text
agentfy collaborators [flags]
```

**Sinônimos:** `agents`

Manage the team of agents: who they are, how they work and what they remember

Manage the team of agents. Each <id> may also be the handle, as marina or @marina.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators brief`

```text
agentfy collaborators brief (<id> --space <id> | --run <id>) [flags]
```

Show the instructions that the agent receives in a space, or that it received in a run

**Argumentos posicionais:** `(<id> --space <id> | --run <id>)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--run` | - | `string` | - | não | show what this run received |
| `--space` | - | `string` | - | não | space of the task |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators coach`

```text
agentfy collaborators coach --space <id> [flags]
```

Start a guided conversation task to create or adjust a collaborator

**Argumentos posicionais:** `--space <id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--collaborator` | - | `string` | - | não | existing collaborator to adjust; empty creates a new one |
| `--space` | - | `string` | - | sim | space where the guided conversation task is created |
| `--text` | - | `string` | - | não | initial description or goal |
| `--text-stdin` | - | `bool` | `false` | não | read the initial description from stdin |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators create`

```text
agentfy collaborators create (--opening <id> | --file <path>) [flags]
```

Hire a collaborator from a ready job, from a JSON file with the fields, or both

**Argumentos posicionais:** `(--opening <id> | --file <path>)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--file` | - | `string` | - | não | JSON file with the fields that differ, or - to read stdin |
| `--name` | - | `string` | - | não | name; the one of the job when absent |
| `--opening` | - | `string` | - | não | job, see: collaborators openings |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators duplicate`

```text
agentfy collaborators duplicate <id> [flags]
```

Hire somebody with the same file, without the notes

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--name` | - | `string` | - | não | name of the new one |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators export`

```text
agentfy collaborators export <id> [flags]
```

Write the file of a collaborator, to import on another installation

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--out` | - | `string` | - | não | new file; the standard output when absent |
| `--output` | - | `string` | - | não | alias for --out |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators import`

```text
agentfy collaborators import [<path>] [flags]
```

Hire from a file of collaborators export, or use - / --stdin to read stdin

**Argumentos posicionais:** `[<path>]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--dry-run` | - | `bool` | `false` | não | validate and preview the result without saving |
| `--into` | - | `string` | - | não | put the file over this collaborator, which keeps its handle, spaces and people |
| `--stdin` | - | `bool` | `false` | não | read the collaborator JSON from stdin |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators limit`

```text
agentfy collaborators limit [flags]
```

See and change how many agents work at the same time in this server

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators limit set`

```text
agentfy collaborators limit set <number> [flags]
```

Change the limit; who is at work goes on (owners and administrators)

**Argumentos posicionais:** `<number>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators limit show`

```text
agentfy collaborators limit show [flags]
```

Show the limit, who works and who waits, and the memory of the computer

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators list`

```text
agentfy collaborators list [flags]
```

List the collaborators that you may see

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | only who works in this space |
| `--status` | - | `string` | - | não | active, paused or archived |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators notes`

```text
agentfy collaborators notes [flags]
```

Manage what a collaborator remembers between tasks

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators notes add`

```text
agentfy collaborators notes add <id> (--text <text> | --text-stdin) [flags]
```

Save a note; an agent writes only in its own file and in the space of its task

**Argumentos posicionais:** `<id> (--text <text> | --text-stdin)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | space of the note; every space when absent |
| `--text` | - | `string` | - | não | the text, which other people of this computer may see while the command runs |
| `--text-stdin` | - | `bool` | `false` | não | read the text from stdin |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators notes list`

```text
agentfy collaborators notes list <id> [flags]
```

List the notes that you may see, the newest first

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators notes remove`

```text
agentfy collaborators notes remove <id> <note> [flags]
```

Erase a note

**Argumentos posicionais:** `<id> <note>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators notes update`

```text
agentfy collaborators notes update <id> <note> (--text <text> | --text-stdin) [flags]
```

Change the text of a note

**Argumentos posicionais:** `<id> <note> (--text <text> | --text-stdin)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--text` | - | `string` | - | não | the text, which other people of this computer may see while the command runs |
| `--text-stdin` | - | `bool` | `false` | não | read the text from stdin |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators openings`

```text
agentfy collaborators openings [flags]
```

List the jobs ready to hire for

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators performance`

```text
agentfy collaborators performance <id> [flags]
```

Show what a collaborator finished in the spaces that you see

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators remove`

```text
agentfy collaborators remove <id> [flags]
```

Take a collaborator off the team; its file and notes are erased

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

## `agentfy collaborators schema`

```text
agentfy collaborators schema [flags]
```

Print the JSON Schema (draft 2020-12) for collaborator files

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators show`

```text
agentfy collaborators show <id> [flags]
```

Show the whole file of a collaborator

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators status`

```text
agentfy collaborators status <id> active|paused|archived [flags]
```

Send a collaborator away, archive it or bring it back; what it is doing goes on

**Argumentos posicionais:** `<id> active|paused|archived`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators talk`

```text
agentfy collaborators talk <id> (--text <text> | --text-stdin) [flags]
```

Send a message; the conversation is a task, and --task goes on with one

**Argumentos posicionais:** `<id> (--text <text> | --text-stdin)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | where a new conversation happens; the default space of the collaborator when absent |
| `--task` | - | `string` | - | não | task of the conversation to go on with |
| `--text` | - | `string` | - | não | the text, which other people of this computer may see while the command runs |
| `--text-stdin` | - | `bool` | `false` | não | read the text from stdin |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy collaborators update`

```text
agentfy collaborators update <id> --file <path> [flags]
```

Change only the fields in a JSON file

Change only the fields in a JSON file. Lists are replaced and null clears a field.
With "revision", a collaborator that changed meanwhile is refused with collaborator-changed.

**Argumentos posicionais:** `<id> --file <path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--file` | - | `string` | - | sim | JSON file, or - to read stdin |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

