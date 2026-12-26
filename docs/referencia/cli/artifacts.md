# CLI: `artifacts`

[Voltar ao índice do CLI](README.md)

Manage the pages that agents make to show the result of a task

Commands neste namespace: **13** (**12** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy artifacts` | Manage the pages that agents make to show the result of a task |
| `agentfy artifacts adopt` | Turn an .html file that a run left in the folder into an artifact of the task |
| `agentfy artifacts cancel-request` | Give up a request that nobody delivered |
| `agentfy artifacts create` | Publish a new artifact in a task |
| `agentfy artifacts export` | Save a page as one file that opens without Agentfy |
| `agentfy artifacts kinds` | List available artifact kinds (built-in and installed) with metadata and instructions |
| `agentfy artifacts list` | List the artifacts, the last changed first |
| `agentfy artifacts remove` | Delete an artifact with every version |
| `agentfy artifacts request` | Ask the agent of a task for an artifact, or for a change in one |
| `agentfy artifacts restore` | Publish an old version again, as the newest one |
| `agentfy artifacts show` | Show one artifact, or the HTML of a version |
| `agentfy artifacts update` | Publish a new version of an artifact, or change its title |
| `agentfy artifacts versions` | List the versions of an artifact, the first one first |

## `agentfy artifacts`

```text
agentfy artifacts [flags]
```

Manage the pages that agents make to show the result of a task

Manage the pages that agents make to show the result of a task.

An artifact is one HTML file that opens isolated and without internet. It may
use the files in /artifact-runtime/: tokens.css, tailwind.js, icons.js,
charts.js and diagram.js. Every change is a new version, and the old ones stay.
A page with a key or the content of a protected file is refused.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy artifacts adopt`

```text
agentfy artifacts adopt --task <id> --path <path> [flags]
```

Turn an .html file that a run left in the folder into an artifact of the task

**Argumentos posicionais:** `--task <id> --path <path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--path` | - | `string` | - | sim | the file, relative to the folder of the space |
| `--task` | - | `string` | - | sim | id of the task |
| `--title` | - | `string` | - | não | title that people read; the one of the page when missing |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy artifacts cancel-request`

```text
agentfy artifacts cancel-request <request-id> [flags]
```

Give up a request that nobody delivered

**Argumentos posicionais:** `<request-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy artifacts create`

```text
agentfy artifacts create --task <id> --slug <slug> --title <title> --kind <kind> (--file <path> | --stdin) [flags]
```

Publish a new artifact in a task

**Argumentos posicionais:** `--task <id> --slug <slug> --title <title> --kind <kind> (--file <path> | --stdin)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `string` | - | não | name of the agent that made it |
| `--description` | - | `string` | - | não | what the page shows, in one line |
| `--file` | - | `string` | - | não | local HTML file with the whole page |
| `--kind` | - | `string` | - | sim | report, panel, compare, slides, checklist, tool, gallery, email, social, document, print, cards, table, timeline or page |
| `--note` | - | `string` | - | não | note of the first version |
| `--request` | - | `string` | - | não | id of the request that it delivers |
| `--slug` | - | `string` | - | sim | short name for the address: lowercase letters, numbers and hyphens |
| `--stdin` | - | `bool` | `false` | não | read the whole page from stdin |
| `--task` | - | `string` | - | sim | id of the task |
| `--title` | - | `string` | - | sim | title that people read |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy artifacts export`

```text
agentfy artifacts export <artifact-id> --out <path> [flags]
```

Save a page as one file that opens without Agentfy

**Argumentos posicionais:** `<artifact-id> --out <path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--out` | - | `string` | - | sim | path of the new file |
| `--version` | - | `int` | `0` | não | version to save; the current one when missing |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy artifacts kinds`

```text
agentfy artifacts kinds [flags]
```

List available artifact kinds (built-in and installed) with metadata and instructions

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy artifacts list`

```text
agentfy artifacts list [flags]
```

List the artifacts, the last changed first

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--kind` | - | `string` | - | não | only of this kind: report, panel, compare, slides, checklist, tool, gallery, email, social, document, print, cards, table, timeline or page |
| `--space` | - | `string` | - | não | only of this space |
| `--task` | - | `string` | - | não | only of this task, with the requests that wait and the .html files that are not artifacts |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy artifacts remove`

```text
agentfy artifacts remove <artifact-id> [flags]
```

Delete an artifact with every version

**Argumentos posicionais:** `<artifact-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy artifacts request`

```text
agentfy artifacts request --task <id> [--text <text>] [--kind <kind> | --artifact <id>] [flags]
```

Ask the agent of a task for an artifact, or for a change in one

Ask the agent of a task for an artifact, or for a change in one.
Without a kind and a text, the agent chooses what to show from what the task already did.
Without an agent at work, one starts for the page. The same request again is a new try.

**Argumentos posicionais:** `--task <id> [--text <text>] [--kind <kind> | --artifact <id>]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--artifact` | - | `string` | - | não | artifact to change |
| `--kind` | - | `string` | - | não | report, panel, compare, slides, checklist, tool, gallery, email, social, document, print, cards, table, timeline or page; the agent chooses when missing |
| `--task` | - | `string` | - | sim | id of the task |
| `--text` | - | `string` | - | não | what to show, or what to change; when missing, what the task already did |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy artifacts restore`

```text
agentfy artifacts restore <artifact-id> --version <n> [flags]
```

Publish an old version again, as the newest one

**Argumentos posicionais:** `<artifact-id> --version <n>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--version` | - | `int` | `0` | sim | version to bring back |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy artifacts show`

```text
agentfy artifacts show <artifact-id> [flags]
```

Show one artifact, or the HTML of a version

**Argumentos posicionais:** `<artifact-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--html` | - | `bool` | `false` | não | print the page |
| `--version` | - | `int` | `0` | não | version of the page; the current one when missing |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy artifacts update`

```text
agentfy artifacts update <artifact-id> --expected-version <n> (--file <path> | --stdin | --patch <path>) [flags]
```

Publish a new version of an artifact, or change its title

**Argumentos posicionais:** `<artifact-id> --expected-version <n> (--file <path> | --stdin | --patch <path>)`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `string` | - | não | name of the agent that made it |
| `--description` | - | `string` | - | não | new description |
| `--expected-version` | - | `int` | `0` | sim | current version that you read; another one is refused |
| `--file` | - | `string` | - | não | local HTML file with the whole page |
| `--note` | - | `string` | - | não | what changed in this version |
| `--patch` | - | `string` | - | não | JSON file with pieces to replace, [{"old","new"}], or - to read stdin |
| `--stdin` | - | `bool` | `false` | não | read the whole page from stdin |
| `--title` | - | `string` | - | não | new title |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy artifacts versions`

```text
agentfy artifacts versions <artifact-id> [flags]
```

List the versions of an artifact, the first one first

**Argumentos posicionais:** `<artifact-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

