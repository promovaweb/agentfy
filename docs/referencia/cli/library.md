# CLI: `library`

[Voltar ao índice do CLI](README.md)

Manage the knowledge library: bases, files, kits and links

Commands neste namespace: **24** (**19** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy library` | Manage the knowledge library: bases, files, kits and links |
| `agentfy library bases` | Manage the bases |
| `agentfy library bases create` | Create an empty base |
| `agentfy library bases delete` | Delete a base, its files and its links |
| `agentfy library bases list` | List the bases |
| `agentfy library bases show` | Show a base with its files and where it is used |
| `agentfy library bases update` | Change a base |
| `agentfy library files` | Manage the files of a base |
| `agentfy library files add` | Save a copy of a local Markdown, picture or PDF in a base |
| `agentfy library files get` | Print a Markdown file, or copy any file with --out |
| `agentfy library files move` | Rename a file or move it to another folder of the base |
| `agentfy library files remove` | Delete a file of a base |
| `agentfy library files write` | Create or change a Markdown file |
| `agentfy library history` | Show who changed the library, the newest first |
| `agentfy library kits` | Manage the knowledge kits, which are not the kits of files of a space |
| `agentfy library kits create` | Create a kit of bases |
| `agentfy library kits delete` | Delete a kit and keep its bases |
| `agentfy library kits list` | List the knowledge kits |
| `agentfy library kits show` | Show a kit with its bases and where it is used |
| `agentfy library kits update` | Change a kit |
| `agentfy library links` | Link bases and kits to a task or to an agent |
| `agentfy library links preview` | Show what the agent is told about the library before its request |
| `agentfy library links set` | Replace what a task or an agent has linked; without flags, unlink everything |
| `agentfy library links show` | Show what a task or an agent has linked |

## `agentfy library`

```text
agentfy library [flags]
```

Manage the knowledge library: bases, files, kits and links

Manage the knowledge library, which is above the spaces: bases of Markdown,
pictures and PDF, kits that put bases together, and what they are linked to.
Only owners and administrators change it. The limit by space holds inside
Agentfy: the AI programs run as your user and can read other folders.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library bases`

```text
agentfy library bases [flags]
```

Manage the bases

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library bases create`

```text
agentfy library bases create --name <name> [flags]
```

Create an empty base

**Argumentos posicionais:** `--name <name>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--description` | - | `string` | - | não | what is in the base, in one line |
| `--icon` | - | `string` | - | não | icon name |
| `--name` | - | `string` | - | sim | name of the base |
| `--space` | - | `stringArray` | `[]` | não | space id where the base is offered (repeatable); every space when absent |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library bases delete`

```text
agentfy library bases delete <base-id> [flags]
```

Delete a base, its files and its links

**Argumentos posicionais:** `<base-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--confirm` | - | `bool` | `false` | não | delete it also when it is in use |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library bases list`

```text
agentfy library bases list [flags]
```

List the bases

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | only what is for this space, with its own knowledge folder |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library bases show`

```text
agentfy library bases show <base-id> [flags]
```

Show a base with its files and where it is used

**Argumentos posicionais:** `<base-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library bases update`

```text
agentfy library bases update <base-id> [flags]
```

Change a base

**Argumentos posicionais:** `<base-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--all-spaces` | - | `bool` | `false` | não | offer the base in every space |
| `--description` | - | `string` | - | não | what is in the base, in one line |
| `--icon` | - | `string` | - | não | icon name |
| `--name` | - | `string` | - | não | name of the base |
| `--space` | - | `stringArray` | `[]` | não | replace the spaces of the base with these (repeatable) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library files`

```text
agentfy library files [flags]
```

Manage the files of a base

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library files add`

```text
agentfy library files add <base-id> <file> [flags]
```

Save a copy of a local Markdown, picture or PDF in a base

**Argumentos posicionais:** `<base-id> <file>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--folder` | - | `string` | - | não | folder inside the base |
| `--replace` | - | `bool` | `false` | não | replace a file with the same name |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library files get`

```text
agentfy library files get <base-id> <path> [flags]
```

Print a Markdown file, or copy any file with --out

**Argumentos posicionais:** `<base-id> <path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--out` | - | `string` | - | não | path of a new local file |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library files move`

```text
agentfy library files move <base-id> <path> <new-path> [flags]
```

Rename a file or move it to another folder of the base

**Argumentos posicionais:** `<base-id> <path> <new-path>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library files remove`

```text
agentfy library files remove <base-id> <path> [flags]
```

Delete a file of a base

**Argumentos posicionais:** `<base-id> <path>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library files write`

```text
agentfy library files write <base-id> <path> [flags]
```

Create or change a Markdown file

**Argumentos posicionais:** `<base-id> <path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--sha256` | - | `string` | - | não | version that was opened, to change a file that exists |
| `--stdin` | - | `bool` | `false` | não | read the content from stdin |
| `--text` | - | `string` | - | não | content of the file |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library history`

```text
agentfy library history [flags]
```

Show who changed the library, the newest first

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--limit` | - | `int` | `100` | não | how many changes, up to 500 |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library kits`

```text
agentfy library kits [flags]
```

Manage the knowledge kits, which are not the kits of files of a space

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library kits create`

```text
agentfy library kits create --name <name> --base <base-id>... [flags]
```

Create a kit of bases

**Argumentos posicionais:** `--name <name> --base <base-id>...`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--base` | - | `stringArray` | `[]` | sim | base id (repeatable) |
| `--description` | - | `string` | - | não | when to use the kit |
| `--icon` | - | `string` | - | não | icon name |
| `--name` | - | `string` | - | sim | name of the kit |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library kits delete`

```text
agentfy library kits delete <kit-id> [flags]
```

Delete a kit and keep its bases

**Argumentos posicionais:** `<kit-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--confirm` | - | `bool` | `false` | não | delete it also when it is in use |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library kits list`

```text
agentfy library kits list [flags]
```

List the knowledge kits

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | only the kits with something for this space |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library kits show`

```text
agentfy library kits show <kit-id> [flags]
```

Show a kit with its bases and where it is used

**Argumentos posicionais:** `<kit-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | tell which bases are for this space |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library kits update`

```text
agentfy library kits update <kit-id> [flags]
```

Change a kit

**Argumentos posicionais:** `<kit-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--base` | - | `stringArray` | `[]` | não | replace the bases of the kit with these (repeatable) |
| `--description` | - | `string` | - | não | when to use the kit |
| `--icon` | - | `string` | - | não | icon name |
| `--name` | - | `string` | - | não | name of the kit |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library links`

```text
agentfy library links [flags]
```

Link bases and kits to a task or to an agent

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library links preview`

```text
agentfy library links preview <task|agent> <id> [flags]
```

Show what the agent is told about the library before its request

**Argumentos posicionais:** `<task|agent> <id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | space of the work, for an agent |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library links set`

```text
agentfy library links set <task|agent> <id> [flags]
```

Replace what a task or an agent has linked; without flags, unlink everything

**Argumentos posicionais:** `<task|agent> <id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--base` | - | `stringArray` | `[]` | não | base id (repeatable) |
| `--kit` | - | `stringArray` | `[]` | não | knowledge kit id (repeatable) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy library links show`

```text
agentfy library links show <task|agent> <id> [flags]
```

Show what a task or an agent has linked

**Argumentos posicionais:** `<task|agent> <id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

