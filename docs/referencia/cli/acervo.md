# CLI: `acervo`

[Voltar ao índice do CLI](README.md)

Keep files at Google that answer questions, one acervo by space

Commands neste namespace: **37** (**30** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy acervo` | Keep files at Google that answer questions, one acervo by space |
| `agentfy acervo accept-notice` | Accept that the files of a space leave this computer |
| `agentfy acervo ask` | Ask the acervo of a space |
| `agentfy acervo batch` | Follow a batch of documents that is being resent or deleted |
| `agentfy acervo batch cancel` | Stop a batch and keep what was already done |
| `agentfy acervo batch show` | Show how a batch is |
| `agentfy acervo delete` | Delete a document at Google and keep the file it came from |
| `agentfy acervo disable` | Turn it off and keep what is at Google |
| `agentfy acervo docs` | List, export, resend or delete documents of an acervo |
| `agentfy acervo docs delete` | Delete one or more documents at Google (requires --confirm-count) |
| `agentfy acervo docs resend` | Resend one or more documents to Google |
| `agentfy acervo enable` | Turn the acervo of a space on |
| `agentfy acervo key` | Keep the key of the Gemini API |
| `agentfy acervo key remove` | Forget a key and leave the files at Google |
| `agentfy acervo key set` | Check a key of the Gemini API and keep it encrypted, read from stdin |
| `agentfy acervo key test` | Check whether the saved key works with Google without revealing it |
| `agentfy acervo knowledge` | Choose which knowledge of a space goes by itself |
| `agentfy acervo knowledge exclude` | Mark an item not to be sent |
| `agentfy acervo knowledge include` | Take the mark away |
| `agentfy acervo knowledge list` | List the knowledge of a space and how each item is in the acervo |
| `agentfy acervo list` | Show the key and the acervo of each space |
| `agentfy acervo questions` | Show who asked what, the newest first, or inspect a question |
| `agentfy acervo questions show` | Show the full saved answer and sources of a question |
| `agentfy acervo reconcile` | Make the list agree with what Google has |
| `agentfy acervo resend` | Send a document again, as its file is now |
| `agentfy acervo send` | Send files to the acervo of a space |
| `agentfy acervo set` | Change the model, the limit and what goes by itself |
| `agentfy acervo show` | Show the acervo of a space |
| `agentfy acervo stores` | Look after everything that the account has at Google |
| `agentfy acervo stores adopt` | Make a repository the one of a space |
| `agentfy acervo stores adopt-doc` | Put a document that is outside in the list of a space |
| `agentfy acervo stores delete` | Delete a repository with everything in it |
| `agentfy acervo stores delete-doc` | Delete at Google a document that is outside |
| `agentfy acervo stores docs` | List what Google has in a repository (from local cache or --refresh) |
| `agentfy acervo stores ignore` | Hide a repository or a document that is outside |
| `agentfy acervo stores list` | List every repository of the account |
| `agentfy acervo stores unignore` | Show it again |

## `agentfy acervo`

```text
agentfy acervo [flags]
```

Keep files at Google that answer questions, one acervo by space

Keep files of a space at Google, with the File Search of the Gemini API, and ask
them questions. The files leave this computer. Only the knowledge of a space that
a person told to keep there goes by itself. The key of the API stays encrypted in
the vault and is read only from stdin.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo accept-notice`

```text
agentfy acervo accept-notice <space-id> [flags]
```

Accept that the files of a space leave this computer

**Argumentos posicionais:** `<space-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--yes` | - | `bool` | `false` | não | accept without a question |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo ask`

```text
agentfy acervo ask --space <space-id> "<question>" [flags]
```

Ask the acervo of a space

Ask the acervo of a space, and nothing else. agentfy consult also answers for a
space without one.

**Argumentos posicionais:** `--space <space-id> "<question>"`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--passages` | - | `int` | `0` | não | how many passages, up to 20 |
| `--passages-only` | - | `bool` | `false` | não | bring the passages without a written answer |
| `--source` | - | `stringSlice` | `[]` | não | only this origin: base, space, artifact, knowledge, media or upload (repeatable) |
| `--space` | - | `string` | - | não | id of the space; the one of the agent at work when absent |
| `--tag` | - | `stringSlice` | `[]` | não | only the documents with this tag (repeatable) |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo batch`

```text
agentfy acervo batch [flags]
```

Follow a batch of documents that is being resent or deleted

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo batch cancel`

```text
agentfy acervo batch cancel <batch-id> [flags]
```

Stop a batch and keep what was already done

**Argumentos posicionais:** `<batch-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo batch show`

```text
agentfy acervo batch show <batch-id> [flags]
```

Show how a batch is

**Argumentos posicionais:** `<batch-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo delete`

```text
agentfy acervo delete <document-id> [flags]
```

Delete a document at Google and keep the file it came from

**Argumentos posicionais:** `<document-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo disable`

```text
agentfy acervo disable <space-id> [flags]
```

Turn it off and keep what is at Google

**Argumentos posicionais:** `<space-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo docs`

```text
agentfy acervo docs [space-id] [flags]
```

List, export, resend or delete documents of an acervo

**Argumentos posicionais:** `[space-id]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--all` | - | `bool` | `false` | não | list documents across all repositories of the account |
| `--csv` | - | `bool` | `false` | não | stream all filtered documents as CSV with all metadata |
| `--cursor` | - | `string` | - | não | cursor returned by the previous page |
| `--ignored` | - | `bool` | `false` | não | include ignored outside documents |
| `--limit` | - | `int` | `50` | não | how many items to return |
| `--offset` | - | `int` | `0` | não | how many items to skip |
| `--order` | - | `string` | - | não | sort direction: asc or desc |
| `--q` | - | `string` | - | não | filter by name or text (accent- and case-insensitive) |
| `--refresh` | - | `bool` | `false` | não | refresh local cache from Google before listing |
| `--sort` | - | `string` | - | não | field to sort by |
| `--source` | - | `string` | - | não | filter by source (knowledge, space, media, artifact, upload, outside, base) |
| `--state` | - | `string` | - | não | filter by state |
| `--store` | - | `string` | - | não | filter to a single Google repository identifier |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo docs delete`

```text
agentfy acervo docs delete <document-id> [document-id...] [flags]
```

Delete one or more documents at Google (requires --confirm-count)

**Argumentos posicionais:** `<document-id> [document-id...]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--confirm-count` | - | `int` | `0` | sim | exact number of documents to delete |
| `--space` | - | `string` | - | não | space id when deleting outside Google documents |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo docs resend`

```text
agentfy acervo docs resend <document-id> [document-id...] [flags]
```

Resend one or more documents to Google

**Argumentos posicionais:** `<document-id> [document-id...]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--wait` | - | `duration` | `2m0s` | não | how long to wait for Google; 0 only puts it in the queue, which the server follows |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo enable`

```text
agentfy acervo enable <space-id> [flags]
```

Turn the acervo of a space on

**Argumentos posicionais:** `<space-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo key`

```text
agentfy acervo key [flags]
```

Keep the key of the Gemini API

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo key remove`

```text
agentfy acervo key remove [flags]
```

Forget a key and leave the files at Google

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--confirm` | - | `bool` | `false` | não | remove it also when an acervo uses it |
| `--space` | - | `string` | - | não | the key of this space; the one of the installation when absent |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo key set`

```text
agentfy acervo key set --stdin [flags]
```

Check a key of the Gemini API and keep it encrypted, read from stdin

**Argumentos posicionais:** `--stdin`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--other-account` | - | `bool` | `false` | não | accept a key of another account and leave behind what is in the old one |
| `--space` | - | `string` | - | não | only for this space; the whole installation when absent |
| `--stdin` | - | `bool` | `false` | não | read the key from stdin |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo key test`

```text
agentfy acervo key test [flags]
```

Check whether the saved key works with Google without revealing it

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | the key of this space; the one of the installation when absent |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo knowledge`

```text
agentfy acervo knowledge [flags]
```

Choose which knowledge of a space goes by itself

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo knowledge exclude`

```text
agentfy acervo knowledge exclude <space-id> <ref> <path> [flags]
```

Mark an item not to be sent

**Argumentos posicionais:** `<space-id> <ref> <path>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo knowledge include`

```text
agentfy acervo knowledge include <space-id> <ref> <path> [flags]
```

Take the mark away

**Argumentos posicionais:** `<space-id> <ref> <path>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo knowledge list`

```text
agentfy acervo knowledge list <space-id> [flags]
```

List the knowledge of a space and how each item is in the acervo

**Argumentos posicionais:** `<space-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo list`

```text
agentfy acervo list [flags]
```

Show the key and the acervo of each space

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo questions`

```text
agentfy acervo questions <space-id> [flags]
```

Show who asked what, the newest first, or inspect a question

**Argumentos posicionais:** `<space-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--cursor` | - | `string` | - | não | cursor returned by the previous page |
| `--limit` | - | `int` | `100` | não | how many items to return |
| `--offset` | - | `int` | `0` | não | how many items to skip |
| `--order` | - | `string` | - | não | sort direction: asc or desc |
| `--origin` | - | `string` | - | não | filter by origin (web, cli, mcp, run) |
| `--q` | - | `string` | - | não | filter by name or text (accent- and case-insensitive) |
| `--sort` | - | `string` | - | não | field to sort by |
| `--state` | - | `string` | - | não | filter by state |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo questions show`

```text
agentfy acervo questions show <question-id> [flags]
```

Show the full saved answer and sources of a question

**Argumentos posicionais:** `<question-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo reconcile`

```text
agentfy acervo reconcile <space-id> [flags]
```

Make the list agree with what Google has

**Argumentos posicionais:** `<space-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo resend`

```text
agentfy acervo resend <document-id> [flags]
```

Send a document again, as its file is now

**Argumentos posicionais:** `<document-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--wait` | - | `duration` | `2m0s` | não | how long to wait for Google; 0 only puts it in the queue, which the server follows |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo send`

```text
agentfy acervo send <space-id> [flags]
```

Send files to the acervo of a space

**Argumentos posicionais:** `<space-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--artifact` | - | `stringArray` | `[]` | não | an artifact, by its id (repeatable) |
| `--base` | - | `stringArray` | `[]` | não | a file of a knowledge base, as <base-id>=<path> (repeatable) |
| `--file` | - | `string` | - | não | a file of this computer |
| `--include-raw` | - | `bool` | `false` | não | send also the raw content of the knowledge items |
| `--knowledge` | - | `stringArray` | `[]` | não | a knowledge item, as <base-id>=<path> (repeatable) |
| `--media` | - | `stringArray` | `[]` | não | a document of the media library, by its id (repeatable) |
| `--path` | - | `stringArray` | `[]` | não | a file of the space, by its path (repeatable) |
| `--tag` | - | `stringSlice` | `[]` | não | tag to filter the questions (repeatable) |
| `--wait` | - | `duration` | `2m0s` | não | how long to wait for Google; 0 only puts it in the queue, which the server follows |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo set`

```text
agentfy acervo set <space-id> [flags]
```

Change the model, the limit and what goes by itself

**Argumentos posicionais:** `<space-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--daily-limit` | - | `int` | `0` | não | questions in 24 hours; 0 is without a limit |
| `--keep-knowledge` | - | `bool` | `false` | não | send the knowledge of the space by itself, when it enters or changes |
| `--model` | - | `string` | - | não | model of Gemini that answers |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo show`

```text
agentfy acervo show <space-id> [flags]
```

Show the acervo of a space

**Argumentos posicionais:** `<space-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo stores`

```text
agentfy acervo stores [flags]
```

Look after everything that the account has at Google

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo stores adopt`

```text
agentfy acervo stores adopt <space-id> <repository> [flags]
```

Make a repository the one of a space

**Argumentos posicionais:** `<space-id> <repository>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo stores adopt-doc`

```text
agentfy acervo stores adopt-doc <space-id> <document> [flags]
```

Put a document that is outside in the list of a space

**Argumentos posicionais:** `<space-id> <document>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo stores delete`

```text
agentfy acervo stores delete <repository> [flags]
```

Delete a repository with everything in it

**Argumentos posicionais:** `<repository>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--confirm` | - | `string` | - | sim | the name of the repository, as the list shows it |
| `--space` | - | `string` | - | não | use the key of this space |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo stores delete-doc`

```text
agentfy acervo stores delete-doc <document> [flags]
```

Delete at Google a document that is outside

**Argumentos posicionais:** `<document>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | use the key of this space |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo stores docs`

```text
agentfy acervo stores docs <repository> [flags]
```

List what Google has in a repository (from local cache or --refresh)

**Argumentos posicionais:** `<repository>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--cursor` | - | `string` | - | não | cursor returned by the previous page |
| `--ignored` | - | `bool` | `false` | não | show also what was ignored |
| `--limit` | - | `int` | `50` | não | how many items to return |
| `--offset` | - | `int` | `0` | não | how many items to skip |
| `--order` | - | `string` | - | não | sort direction: asc or desc |
| `--q` | - | `string` | - | não | filter by name or text (accent- and case-insensitive) |
| `--refresh` | - | `bool` | `false` | não | fetch fresh list from Google and update local cache |
| `--sort` | - | `string` | - | não | field to sort by |
| `--source` | - | `string` | - | não | filter by source (knowledge, space, media, artifact, upload, outside, base) |
| `--space` | - | `string` | - | não | use the key of this space |
| `--state` | - | `string` | - | não | filter by state |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo stores ignore`

```text
agentfy acervo stores ignore <identifier> [flags]
```

Hide a repository or a document that is outside

**Argumentos posicionais:** `<identifier>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo stores list`

```text
agentfy acervo stores list [flags]
```

List every repository of the account

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--ignored` | - | `bool` | `false` | não | show also what was ignored |
| `--space` | - | `string` | - | não | use the key of this space |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy acervo stores unignore`

```text
agentfy acervo stores unignore <identifier> [flags]
```

Show it again

**Argumentos posicionais:** `<identifier>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

