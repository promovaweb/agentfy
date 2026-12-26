# CLI: `chat`

[Voltar ao índice do CLI](README.md)

Create and continue standalone AI conversations

Commands neste namespace: **21** (**18** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy chat` | Create and continue standalone AI conversations |
| `agentfy chat archive` | Archive a conversation |
| `agentfy chat artifacts` | List or publish artifacts linked to a conversation |
| `agentfy chat artifacts create` | Publish an HTML artifact linked to a conversation |
| `agentfy chat artifacts list` | List artifacts linked to a conversation |
| `agentfy chat attachments` | List, upload or copy attachments of a conversation |
| `agentfy chat attachments get` | Copy the file of an attachment to a new local file |
| `agentfy chat attachments list` | List attachments of a conversation |
| `agentfy chat attachments upload` | Upload a file attachment to a conversation |
| `agentfy chat context` | Show or set automations attached as context to a conversation |
| `agentfy chat create` | Start a new standalone conversation |
| `agentfy chat delete` | Delete a conversation record (folder kept unless --delete-folder is set) |
| `agentfy chat interrupt` | Interrupt the active turn of a conversation |
| `agentfy chat list` | List standalone conversations visible to the user |
| `agentfy chat move` | Move an idle standalone conversation into a project |
| `agentfy chat promote` | Promote a conversation into a task with the request built from its history |
| `agentfy chat prompt-preview` | Preview the initial prompt context of a conversation, including linked media |
| `agentfy chat rename` | Rename a conversation |
| `agentfy chat send` | Send a message to a conversation |
| `agentfy chat show` | Show a conversation with its messages, files and artifacts |
| `agentfy chat unarchive` | Unarchive a conversation |

## `agentfy chat`

```text
agentfy chat [flags]
```

Create and continue standalone AI conversations

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat archive`

```text
agentfy chat archive <id> [flags]
```

Archive a conversation

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat artifacts`

```text
agentfy chat artifacts [flags]
```

List or publish artifacts linked to a conversation

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat artifacts create`

```text
agentfy chat artifacts create <id> [flags]
```

Publish an HTML artifact linked to a conversation

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `string` | - | não | agent name |
| `--description` | - | `string` | - | não | short description |
| `--file` | - | `string` | - | não | path to HTML file (defaults to stdin) |
| `--kind` | - | `string` | `report` | não | artifact kind |
| `--slug` | - | `string` | - | não | artifact slug (required) |
| `--title` | - | `string` | - | não | artifact title (required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat artifacts list`

```text
agentfy chat artifacts list <id> [flags]
```

List artifacts linked to a conversation

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat attachments`

```text
agentfy chat attachments [flags]
```

List, upload or copy attachments of a conversation

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat attachments get`

```text
agentfy chat attachments get <id> <attachment-id> --out <path> [flags]
```

Copy the file of an attachment to a new local file

**Argumentos posicionais:** `<id> <attachment-id> --out <path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--out` | - | `string` | - | sim | path of the new file |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat attachments list`

```text
agentfy chat attachments list <id> [flags]
```

List attachments of a conversation

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat attachments upload`

```text
agentfy chat attachments upload <id> <file> [flags]
```

Upload a file attachment to a conversation

**Argumentos posicionais:** `<id> <file>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat context`

```text
agentfy chat context <chat-id> [flags]
```

Show or set automations attached as context to a conversation

**Argumentos posicionais:** `<chat-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--clear` | - | `bool` | `false` | não | clear all context automations |
| `--task` | - | `stringSlice` | `[]` | não | automation ids to attach as context |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat create`

```text
agentfy chat create [flags]
```

Start a new standalone conversation

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--agent` | - | `string` | - | não | optional team agent (collaborator) id |
| `--effort` | - | `string` | - | não | effort level: quick, normal or high |
| `--intelligence` | - | `string` | - | não | intelligence level: fast, balanced or capable |
| `--message` | - | `string` | - | não | first message to send |
| `--model` | - | `string` | - | não | model name |
| `--program` | - | `string` | - | não | AI program id |
| `--space` | - | `string` | - | não | space id (required) |
| `--title` | - | `string` | - | não | conversation title (optional; derived from message) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat delete`

```text
agentfy chat delete <id> [flags]
```

Delete a conversation record (folder kept unless --delete-folder is set)

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--delete-folder` | - | `bool` | `false` | não | also delete the conversation folder on disk |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat interrupt`

```text
agentfy chat interrupt <id> [flags]
```

Interrupt the active turn of a conversation

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat list`

```text
agentfy chat list [flags]
```

List standalone conversations visible to the user

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--archived` | - | `bool` | `false` | não | include archived conversations |
| `--q` | - | `string` | - | não | search conversations by title |
| `--space` | - | `string` | - | não | filter by space id |
| `--state` | - | `string` | - | não | filter by state: active, waiting, idle or archived |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat move`

```text
agentfy chat move <chat-id> [flags]
```

Move an idle standalone conversation into a project

**Argumentos posicionais:** `<chat-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--project` | - | `string` | - | não | destination project id (required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat promote`

```text
agentfy chat promote <id> [flags]
```

Promote a conversation into a task with the request built from its history

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--title` | - | `string` | - | não | override the title of the created task |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat prompt-preview`

```text
agentfy chat prompt-preview <chat-id> [flags]
```

Preview the initial prompt context of a conversation, including linked media

**Argumentos posicionais:** `<chat-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat rename`

```text
agentfy chat rename <id> [flags]
```

Rename a conversation

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--title` | - | `string` | - | não | new conversation title (required) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat send`

```text
agentfy chat send <id> [flags]
```

Send a message to a conversation

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--file` | - | `stringArray` | `[]` | não | file path to include with the message |
| `--text` | - | `string` | - | não | message text (defaults to stdin) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat show`

```text
agentfy chat show <id> [flags]
```

Show a conversation with its messages, files and artifacts

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chat unarchive`

```text
agentfy chat unarchive <id> [flags]
```

Unarchive a conversation

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

