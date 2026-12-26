# CLI: `knowledge`

[Voltar ao índice do CLI](README.md)

Keep, find and link items of knowledge

Commands neste namespace: **32** (**26** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy knowledge` | Keep, find and link items of knowledge |
| `agentfy knowledge about` | Keep the item that tells what a space is about |
| `agentfy knowledge about dismiss` | Skip the invitation to write the about of a space, or bring it back |
| `agentfy knowledge about remove` | Delete the about of a space and its answers |
| `agentfy knowledge about set` | Write the about of a space from the answers, keeping the ones that are not given |
| `agentfy knowledge about show` | Show the about of a space and the answers it was written from |
| `agentfy knowledge always` | Choose the items that the AI reads in every work of a space |
| `agentfy knowledge always list` | List the items that the AI reads in every work of a space |
| `agentfy knowledge always off` | Stop the AI from reading an item in every work |
| `agentfy knowledge always on` | Make the AI read an item in every work of its space |
| `agentfy knowledge create` | Write an item from its parts |
| `agentfy knowledge draft` | Turn a conversation, a project, an assistant, a task, an artifact or a text into a draft to review |
| `agentfy knowledge drafts` | See and discard your drafts |
| `agentfy knowledge drafts discard` | Throw a draft away |
| `agentfy knowledge drafts list` | List your drafts |
| `agentfy knowledge drafts show` | Show a draft |
| `agentfy knowledge index` | Inspect or rebuild the local knowledge search index |
| `agentfy knowledge index rebuild` | Rebuild the local knowledge search index of a space |
| `agentfy knowledge index status` | Show the local index status of a space |
| `agentfy knowledge link` | Link knowledge, and leave what is already linked |
| `agentfy knowledge links` | Show the knowledge that is linked |
| `agentfy knowledge list` | List the items of a space, with those of the bases that serve it |
| `agentfy knowledge move` | Move an item to another base, or between a base and the folder of a space, with its raw text and its links |
| `agentfy knowledge preview` | Show what the AI receives of the linked knowledge |
| `agentfy knowledge remove` | Delete a knowledge item and optionally remove it from Google Acervo |
| `agentfy knowledge save` | Save a reviewed draft, or a file that is in the format |
| `agentfy knowledge search` | Search the local knowledge index of a space |
| `agentfy knowledge show` | Show an item |
| `agentfy knowledge suggest` | Inspect or toggle automatic knowledge suggestions |
| `agentfy knowledge suggest set` | Turn automatic knowledge suggestions on or off |
| `agentfy knowledge suggest status` | Show automatic knowledge suggestion settings |
| `agentfy knowledge unlink` | Take knowledge out, and leave the rest |

## `agentfy knowledge`

```text
agentfy knowledge [flags]
```

Keep, find and link items of knowledge

Keep, find and link items of knowledge. An item is a Markdown file with a
summary, the content, questions and links; next to it there may be a .raw.md
file with the original material. Items live in the folder conhecimento/ of a
space, whose base id is space:<space id>, or in a base of the library.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge about`

```text
agentfy knowledge about [flags]
```

Keep the item that tells what a space is about

Keep the item that tells what a space is about: a company, a project or a
person. It is the file conhecimento/sobre.md of the space, written from a few
answers, and the AI reads it in every work there, before the request.

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge about dismiss`

```text
agentfy knowledge about dismiss [flags]
```

Skip the invitation to write the about of a space, or bring it back

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | sim | space id |
| `--undo` | - | `bool` | `false` | não | show the invitation again |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge about remove`

```text
agentfy knowledge about remove [flags]
```

Delete the about of a space and its answers

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | sim | space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge about set`

```text
agentfy knowledge about set [flags]
```

Write the about of a space from the answers, keeping the ones that are not given

Write the about of a space from the answers. Every answer is optional, and one
that is not given stays as it is. The text is written again from the answers:
a text that somebody changed by hand is replaced.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--audience` | - | `string` | - | não | for whom |
| `--avoid` | - | `string` | - | não | what the AI must never do or say |
| `--kind` | - | `string` | - | não | what the space is for: company, project or personal |
| `--links` | - | `string` | - | não | site and social networks |
| `--name` | - | `string` | - | não | name of the company, of the project or of the person |
| `--offer` | - | `string` | - | não | what it does and what it sells |
| `--space` | - | `string` | - | sim | space id |
| `--tone` | - | `string` | - | não | how to talk: close, professional, technical or other |
| `--tone-other` | - | `string` | - | não | how to talk, in your words, with --tone other |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge about show`

```text
agentfy knowledge about show [flags]
```

Show the about of a space and the answers it was written from

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | sim | space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge always`

```text
agentfy knowledge always [flags]
```

Choose the items that the AI reads in every work of a space

Choose the items that the AI reads in every work of a space, before the
request. Only items in the format, of the folder conhecimento/ of the space,
can be marked: up to 5 items, 3000 letters of each one and 8000 of all.

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge always list`

```text
agentfy knowledge always list [flags]
```

List the items that the AI reads in every work of a space

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | sim | space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge always off`

```text
agentfy knowledge always off <base id> <path> [flags]
```

Stop the AI from reading an item in every work

**Argumentos posicionais:** `<base id> <path>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge always on`

```text
agentfy knowledge always on <base id> <path> [flags]
```

Make the AI read an item in every work of its space

**Argumentos posicionais:** `<base id> <path>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge create`

```text
agentfy knowledge create [flags]
```

Write an item from its parts

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--base` | - | `string` | - | não | keep it in this base of the library |
| `--content` | - | `string` | - | não | file with the part Conteúdo |
| `--links` | - | `string` | - | não | text of the part Links |
| `--overview` | - | `string` | - | não | text of the part Resumo |
| `--path` | - | `string` | - | não | name of the file; made from the title when empty |
| `--questions` | - | `string` | - | não | text of the part Perguntas e respostas |
| `--raw` | - | `string` | - | não | file with the raw text |
| `--replace` | - | `bool` | `false` | não | exchange the file that has this name |
| `--space` | - | `string` | - | não | keep it in the folder conhecimento/ of this space |
| `--summary` | - | `string` | - | não | one line for the lists |
| `--tag` | - | `stringArray` | `[]` | não | tag (repeatable) |
| `--text` | - | `string` | - | não | text of the part Conteúdo |
| `--title` | - | `string` | - | sim | title of the item |
| `--version` | - | `string` | - | não | refuse when the file is no longer this version |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge draft`

```text
agentfy knowledge draft [id] [flags]
```

Turn a conversation, a project, an assistant, a task, an artifact or a text into a draft to review

Turn what is in Agentfy into a draft to review. The AI writes the parts, which
may take some minutes. Nothing becomes knowledge before knowledge save.

**Argumentos posicionais:** `[id]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--file` | - | `string` | - | não | file with the text, for --from text |
| `--from` | - | `string` | `chat` | não | chat, project, assistant, task, artifact or text |
| `--out` | - | `string` | - | não | write the draft in this .md file, with the raw text next to it |
| `--raw` | - | `bool` | `false` | não | keep only the raw text, without the AI |
| `--space` | - | `string` | - | não | space of the item; the one of the origin when empty |
| `--text` | - | `string` | - | não | the text, for --from text |
| `--title` | - | `string` | - | não | title; the AI suggests one when empty |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge drafts`

```text
agentfy knowledge drafts [flags]
```

See and discard your drafts

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge drafts discard`

```text
agentfy knowledge drafts discard <id> [flags]
```

Throw a draft away

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge drafts list`

```text
agentfy knowledge drafts list [flags]
```

List your drafts

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | only of this space |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge drafts show`

```text
agentfy knowledge drafts show <id> [flags]
```

Show a draft

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge index`

```text
agentfy knowledge index [flags]
```

Inspect or rebuild the local knowledge search index

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge index rebuild`

```text
agentfy knowledge index rebuild [flags]
```

Rebuild the local knowledge search index of a space

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | sim | space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge index status`

```text
agentfy knowledge index status [flags]
```

Show the local index status of a space

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | sim | space id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge link`

```text
agentfy knowledge link <task|agent|chat|project|assistant> <id> [flags]
```

Link knowledge, and leave what is already linked

**Argumentos posicionais:** `<task|agent|chat|project|assistant> <id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--base` | - | `stringArray` | `[]` | não | base id (repeatable) |
| `--item` | - | `stringArray` | `[]` | não | item, as <base id>/<path> (repeatable) |
| `--kit` | - | `stringArray` | `[]` | não | knowledge kit id (repeatable) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge links`

```text
agentfy knowledge links <task|agent|chat|project|assistant> <id> [flags]
```

Show the knowledge that is linked

**Argumentos posicionais:** `<task|agent|chat|project|assistant> <id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge list`

```text
agentfy knowledge list [flags]
```

List the items of a space, with those of the bases that serve it

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--query` | - | `string` | - | não | words to find in the title, the summary, the tags and the text |
| `--space` | - | `string` | - | sim | space id |
| `--tag` | - | `string` | - | não | only with this tag |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge move`

```text
agentfy knowledge move <base id> <path> [flags]
```

Move an item to another base, or between a base and the folder of a space, with its raw text and its links

**Argumentos posicionais:** `<base id> <path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--to` | - | `string` | - | sim | base id of the destination; space:<space id> is the folder of a space |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge preview`

```text
agentfy knowledge preview <task|agent|chat|project|assistant> <id> [flags]
```

Show what the AI receives of the linked knowledge

**Argumentos posicionais:** `<task|agent|chat|project|assistant> <id>`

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

## `agentfy knowledge remove`

```text
agentfy knowledge remove <base id> <path> [flags]
```

Delete a knowledge item and optionally remove it from Google Acervo

**Argumentos posicionais:** `<base id> <path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--from-acervo` | - | `bool` | `false` | não | also delete the document from Google Acervo; if Google fails, the local item is kept |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge save`

```text
agentfy knowledge save [flags]
```

Save a reviewed draft, or a file that is in the format

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--base` | - | `string` | - | não | keep it in this base of the library |
| `--draft` | - | `string` | - | não | draft that was reviewed; it leaves after the item is saved |
| `--file` | - | `string` | - | não | Markdown file with the item; the .raw.md next to it goes along |
| `--path` | - | `string` | - | não | name of the file; made from the title when empty |
| `--replace` | - | `bool` | `false` | não | exchange the file that has this name |
| `--space` | - | `string` | - | não | keep it in the folder conhecimento/ of this space |
| `--version` | - | `string` | - | não | refuse when the file is no longer this version |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge search`

```text
agentfy knowledge search <query> [flags]
```

Search the local knowledge index of a space

**Argumentos posicionais:** `<query>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--limit` | - | `int` | `0` | não | maximum results (1-50) |
| `--space` | - | `string` | - | sim | space id |
| `--tag` | - | `stringSlice` | `[]` | não | filter by tag |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge show`

```text
agentfy knowledge show <base id> <path> [flags]
```

Show an item

**Argumentos posicionais:** `<base id> <path>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--raw` | - | `bool` | `false` | não | bring the raw text too |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge suggest`

```text
agentfy knowledge suggest [flags]
```

Inspect or toggle automatic knowledge suggestions

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge suggest set`

```text
agentfy knowledge suggest set [flags]
```

Turn automatic knowledge suggestions on or off

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--clear` | - | `bool` | `false` | não | remove a per-work override |
| `--off` | - | `bool` | `false` | não | disable automatic suggestions |
| `--on` | - | `bool` | `false` | não | enable automatic suggestions |
| `--space` | - | `string` | - | sim | space id |
| `--target-id` | - | `string` | - | não | work item id |
| `--target-type` | - | `string` | - | não | work type: chat, project, assistant or task |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge suggest status`

```text
agentfy knowledge suggest status [flags]
```

Show automatic knowledge suggestion settings

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | sim | space id |
| `--target-id` | - | `string` | - | não | work item id |
| `--target-type` | - | `string` | - | não | work type: chat, project, assistant or task |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy knowledge unlink`

```text
agentfy knowledge unlink <task|agent|chat|project|assistant> <id> [flags]
```

Take knowledge out, and leave the rest

**Argumentos posicionais:** `<task|agent|chat|project|assistant> <id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--base` | - | `stringArray` | `[]` | não | base id (repeatable) |
| `--item` | - | `stringArray` | `[]` | não | item, as <base id>/<path> (repeatable) |
| `--kit` | - | `stringArray` | `[]` | não | knowledge kit id (repeatable) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

