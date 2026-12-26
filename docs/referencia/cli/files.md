# CLI: `files`

[Voltar ao índice do CLI](README.md)

Browse, read and edit files inside a space root folder

Commands neste namespace: **8** (**7** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy files` | Browse, read and edit files inside a space root folder |
| `agentfy files list` | List files in a space folder or filtered view |
| `agentfy files mkdir` | Create a folder inside a space |
| `agentfy files move` | Rename a file or folder, or move it into an existing folder |
| `agentfy files put` | Upload one or more local files into a space folder |
| `agentfy files remove` | Permanently remove files or folders inside a space |
| `agentfy files show` | Show a text file or download any file with --output |
| `agentfy files write` | Write UTF-8 text from stdin to an existing file |

## `agentfy files`

```text
agentfy files [flags]
```

Browse, read and edit files inside a space root folder

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy files list`

```text
agentfy files list <space> [folder] [flags]
```

List files in a space folder or filtered view

**Argumentos posicionais:** `<space> [folder]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--cursor` | - | `string` | - | não | pagination cursor from a previous list call |
| `--view` | - | `string` | `all` | não | view filter: all, docs, images or agents |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy files mkdir`

```text
agentfy files mkdir <space> <folder> [flags]
```

Create a folder inside a space

**Argumentos posicionais:** `<space> <folder>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy files move`

```text
agentfy files move <space> <from> <to> [flags]
```

Rename a file or folder, or move it into an existing folder

**Argumentos posicionais:** `<space> <from> <to>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy files put`

```text
agentfy files put <space> <local-file>... [flags]
```

Upload one or more local files into a space folder

**Argumentos posicionais:** `<space> <local-file>...`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--to` | - | `string` | - | não | destination folder relative to the space root |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy files remove`

```text
agentfy files remove <space> <path>... [flags]
```

Permanently remove files or folders inside a space

**Argumentos posicionais:** `<space> <path>...`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--yes` | - | `bool` | `false` | não | skip confirmation prompt |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy files show`

```text
agentfy files show <space> <file> [flags]
```

Show a text file or download any file with --output

**Argumentos posicionais:** `<space> <file>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--output` | - | `string` | - | não | download any file type to a local path |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy files write`

```text
agentfy files write <space> <file> [flags]
```

Write UTF-8 text from stdin to an existing file

**Argumentos posicionais:** `<space> <file>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--force` | - | `bool` | `false` | não | overwrite without checking the version |
| `--version` | - | `string` | - | não | expected SHA-256 version read before editing |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

