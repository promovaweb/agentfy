# CLI: `media`

[Voltar ao índice do CLI](README.md)

Manage the Mídias library: logos, screenshots, images, audio, video and PDFs

Commands neste namespace: **12** (**11** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy media` | Manage the Mídias library: logos, screenshots, images, audio, video and PDFs |
| `agentfy media add` | Add a local file to the Mídias library |
| `agentfy media import` | Copy an attachment, space file or artifact into Mídias without changing the source |
| `agentfy media link` | Link a media item to a chat, project, assistant, task or agent |
| `agentfy media links` | Show or replace media items linked to a target |
| `agentfy media list` | List media items visible to the user |
| `agentfy media preview` | Preview how linked media appear in the AI prompt |
| `agentfy media remove` | Delete a media item from disk and database |
| `agentfy media replace` | Replace the file of an existing media item keeping its id, metadata and links |
| `agentfy media show` | Show metadata and usage of one media item |
| `agentfy media unlink` | Unlink a media item from a chat, project, assistant, task or agent |
| `agentfy media update` | Update name, description or tags of a media item, or change where it is valid |

## `agentfy media`

```text
agentfy media [flags]
```

Manage the Mídias library: logos, screenshots, images, audio, video and PDFs

Manage space and global media files, copy files from attachments, space files or artifacts without duplicating, and link them to chats, projects, assistants, automations and agents.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy media add`

```text
agentfy media add <file-path> [flags]
```

Add a local file to the Mídias library

**Argumentos posicionais:** `<file-path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--all-spaces` | - | `bool` | `false` | não | store as global media (owners and administrators only) |
| `--description` | - | `string` | - | não | short description of what this media is for |
| `--name` | - | `string` | - | não | optional display filename |
| `--space` | - | `string` | - | não | space id where the media lives |
| `--tag` | - | `stringArray` | `[]` | não | tag (repeatable) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy media import`

```text
agentfy media import [flags]
```

Copy an attachment, space file or artifact into Mídias without changing the source

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--all-spaces` | - | `bool` | `false` | não | store as global media |
| `--conversation` | - | `string` | - | não | conversation id (for chat-attachment) |
| `--description` | - | `string` | - | não | short description |
| `--name` | - | `string` | - | não | optional display filename |
| `--path` | - | `string` | - | não | relative file path inside the space (for space-file) |
| `--source` | - | `string` | - | sim | origin: task-attachment, chat-attachment, space-file or artifact |
| `--source-id` | - | `string` | - | não | attachment or artifact id |
| `--source-space` | - | `string` | - | não | space id of the source file (for space-file) |
| `--space` | - | `string` | - | não | destination space id |
| `--tag` | - | `stringArray` | `[]` | não | tag (repeatable) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy media link`

```text
agentfy media link <chat|project|assistant|task|agent> <target-id> <media-id> [flags]
```

Link a media item to a chat, project, assistant, task or agent

**Argumentos posicionais:** `<chat|project|assistant|task|agent> <target-id> <media-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy media links`

```text
agentfy media links <chat|project|assistant|task|agent> <target-id> [flags]
```

Show or replace media items linked to a target

**Argumentos posicionais:** `<chat|project|assistant|task|agent> <target-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--media` | - | `stringArray` | `[]` | não | replace all linked media ids (repeatable) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy media list`

```text
agentfy media list [flags]
```

List media items visible to the user

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--kind` | - | `string` | - | não | filter kind: image, video, audio or document |
| `--q` | - | `string` | - | não | search in name, description and tags |
| `--scope` | - | `string` | - | não | filter scope: all, global or space |
| `--space` | - | `string` | - | não | filter by space id (includes global media) |
| `--tag` | - | `string` | - | não | filter by tag |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy media preview`

```text
agentfy media preview <chat|project|assistant|task|agent> <target-id> [flags]
```

Preview how linked media appear in the AI prompt

**Argumentos posicionais:** `<chat|project|assistant|task|agent> <target-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | space id (required for agents) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy media remove`

```text
agentfy media remove <media-id> [flags]
```

Delete a media item from disk and database

**Argumentos posicionais:** `<media-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--confirm` | - | `bool` | `false` | não | delete even when linked to conversations, projects, assistants, automations or agents |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy media replace`

```text
agentfy media replace <media-id> <file-path> [flags]
```

Replace the file of an existing media item keeping its id, metadata and links

**Argumentos posicionais:** `<media-id> <file-path>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy media show`

```text
agentfy media show <media-id> [flags]
```

Show metadata and usage of one media item

**Argumentos posicionais:** `<media-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy media unlink`

```text
agentfy media unlink <chat|project|assistant|task|agent> <target-id> <media-id> [flags]
```

Unlink a media item from a chat, project, assistant, task or agent

**Argumentos posicionais:** `<chat|project|assistant|task|agent> <target-id> <media-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy media update`

```text
agentfy media update <media-id> [flags]
```

Update name, description or tags of a media item, or change where it is valid

**Argumentos posicionais:** `<media-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--all-spaces` | - | `bool` | `false` | não | make the item valid in every space, keeping its id and links |
| `--description` | - | `string` | - | não | new description |
| `--name` | - | `string` | - | não | new name |
| `--space` | - | `string` | - | não | space id that keeps the item from now on |
| `--tag` | - | `stringArray` | `[]` | não | replace tags (repeatable) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

