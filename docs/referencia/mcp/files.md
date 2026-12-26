# MCP: `files`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **7**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `files_create` | HTTP (`files:write`) e stdio | Create a new file inside a space root folder from UTF-8 text or base64 content (up to 2 MiB), without overwriting existing files. |
| `files_list` | HTTP (`files:read`) e stdio | List folders and files inside a space root folder, or filter by view (all, docs, images, agents). |
| `files_mkdir` | HTTP (`files:write`) e stdio | Create a new folder inside a space root folder. |
| `files_move` | HTTP (`files:write`) e stdio | Rename a file or folder, or move it into another folder inside the same space, without overwriting existing items. |
| `files_read` | HTTP (`files:read`) e stdio | Read metadata, version and displayable text content of one file inside a space root folder. |
| `files_remove` | HTTP (`files:write`) e stdio | Permanently remove files or folders inside a space root folder. Call first without confirm to preview; repeat with confirm=true to delete. |
| `files_write` | HTTP (`files:write`) e stdio | Atomically update an existing UTF-8 text file inside a space root folder. Requires the version returned by files_read. |

## `files_create`

Create a new file inside a space root folder from UTF-8 text or base64 content (up to 2 MiB), without overwriting existing files.

**Acesso:** responde por HTTP com permissão `files:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `content` | `string` | não | - | - | UTF-8 text content of the new file (up to 2 MiB) |
| `contentBase64` | `string` | não | - | - | base64-encoded binary content of the new file (up to 2 MiB) |
| `path` | `string` | sim | - | - | relative destination file path inside the space root |
| `space` | `string` | sim | - | - | id of the space |

## `files_list`

List folders and files inside a space root folder, or filter by view (all, docs, images, agents).

**Acesso:** responde por HTTP com permissão `files:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `cursor` | `string` | não | - | - | pagination cursor from a previous call |
| `path` | `string` | não | - | - | relative folder path inside the space root |
| `space` | `string` | sim | - | - | id of the space |
| `view` | `string` | não | - | - | view filter: all, docs, images or agents |

## `files_mkdir`

Create a new folder inside a space root folder.

**Acesso:** responde por HTTP com permissão `files:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `path` | `string` | sim | - | - | relative folder path to create inside the space root |
| `space` | `string` | sim | - | - | id of the space |

## `files_move`

Rename a file or folder, or move it into another folder inside the same space, without overwriting existing items.

**Acesso:** responde por HTTP com permissão `files:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `from` | `string` | sim | - | - | relative source path inside the space root |
| `space` | `string` | sim | - | - | id of the space |
| `to` | `string` | sim | - | - | destination folder or new relative path inside the space root |

## `files_read`

Read metadata, version and displayable text content of one file inside a space root folder.

**Acesso:** responde por HTTP com permissão `files:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `path` | `string` | sim | - | - | relative file path inside the space root |
| `space` | `string` | sim | - | - | id of the space |

## `files_remove`

Permanently remove files or folders inside a space root folder. Call first without confirm to preview; repeat with confirm=true to delete.

**Acesso:** responde por HTTP com permissão `files:write` e por stdio na máquina.

**Efeito:** alteração destrutiva.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `confirm` | `boolean` | não | - | - | must be true to actually remove items; omit or false to preview |
| `paths` | `null \| array<string>` | sim | - | - | relative file or folder paths to permanently remove |
| `space` | `string` | sim | - | - | id of the space |

## `files_write`

Atomically update an existing UTF-8 text file inside a space root folder. Requires the version returned by files_read.

**Acesso:** responde por HTTP com permissão `files:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `content` | `string` | sim | - | - | new UTF-8 text content of the file |
| `path` | `string` | sim | - | - | relative file path inside the space root |
| `space` | `string` | sim | - | - | id of the space |
| `version` | `string` | sim | - | - | SHA-256 version returned by files_read |

