# MCP: `media`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **12**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `media_add` | Apenas local (stdio) | Copy a local image, video, audio or PDF into Mídias, deduplicating by sha256 within the same scope. |
| `media_import` | HTTP (`tasks:write`) e stdio | Copy an attachment, space file or artifact image into Mídias without changing the source. |
| `media_link` | HTTP (`tasks:write`) e stdio | Link one media item to a chat, project, assistant, task or agent. |
| `media_links_preview` | HTTP (`tasks:read`) e stdio | Preview the prompt text and file paths for media linked to a target. |
| `media_links_set` | HTTP (`tasks:write`) e stdio | Replace the list of media items linked to a chat, project, assistant, task or agent. |
| `media_links_show` | HTTP (`tasks:read`) e stdio | List media items linked to a chat, project, assistant, task or agent. |
| `media_list` | HTTP (`tasks:read`) e stdio | List logos, screenshots, images, audio, video and PDFs in the Mídias library with optional text, tag, kind and space filters. |
| `media_remove` | HTTP (`tasks:write`) e stdio | Remove a media item. If linked anywhere, returns in-use until confirm is true. |
| `media_replace` | Apenas local (stdio) | Replace the file of an existing media item from a local path, keeping its id, name, description, tags and links. |
| `media_show` | HTTP (`tasks:read`) e stdio | Return metadata, local path and current usage of one media item. |
| `media_unlink` | HTTP (`tasks:write`) e stdio | Unlink one media item from a chat, project, assistant, task or agent. |
| `media_update` | HTTP (`tasks:write`) e stdio | Update name, description or tags of a media item, or change where it is valid (every space or one space) keeping its id and links. |

## `media_add`

Copy a local image, video, audio or PDF into Mídias, deduplicating by sha256 within the same scope.

**Acesso:** apenas na máquina (stdio). Motivo: reads any file of this computer by its path.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `allSpaces` | `boolean` | não | - | - | store as global media (owners and administrators only) |
| `as` | `string` | não | - | - | username to act as |
| `description` | `string` | não | - | - | short description of what this media is for |
| `filePath` | `string` | sim | - | - | absolute path of a local PNG, JPEG, WebP, GIF, SVG, PDF, MP4, WebM, MP3 or WAV file |
| `name` | `string` | não | - | - | optional display filename |
| `spaceId` | `string` | não | - | - | space id; leave empty and set allSpaces=true for global media |
| `tags` | `null \| array<string>` | não | - | - | optional tags |

## `media_import`

Copy an attachment, space file or artifact image into Mídias without changing the source.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `allSpaces` | `boolean` | não | - | - | store as global media |
| `as` | `string` | não | - | - | username to act as |
| `conversationId` | `string` | não | - | - | conversation id when source is chat_attachment |
| `description` | `string` | não | - | - | short description |
| `name` | `string` | não | - | - | optional display filename |
| `path` | `string` | não | - | - | relative path when source is space_file |
| `source` | `string` | sim | - | - | origin: task_attachment, chat_attachment, space_file or artifact |
| `sourceId` | `string` | não | - | - | attachment or artifact id |
| `sourceSpaceId` | `string` | não | - | - | space id when source is space_file |
| `spaceId` | `string` | não | - | - | destination space id |
| `tags` | `null \| array<string>` | não | - | - | optional tags |

## `media_link`

Link one media item to a chat, project, assistant, task or agent.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `mediaId` | `string` | sim | - | - | media item id |
| `targetId` | `string` | sim | - | - | id of the target |
| `targetType` | `string` | sim | - | - | chat, project, assistant, task or agent |

## `media_links_preview`

Preview the prompt text and file paths for media linked to a target.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `spaceId` | `string` | não | - | - | space id (required for agents) |
| `targetId` | `string` | sim | - | - | id of the target |
| `targetType` | `string` | sim | - | - | chat, project, assistant, task or agent |

## `media_links_set`

Replace the list of media items linked to a chat, project, assistant, task or agent.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `mediaIds` | `null \| array<string>` | sim | - | - | ordered list of media ids to link |
| `targetId` | `string` | sim | - | - | id of the target |
| `targetType` | `string` | sim | - | - | chat, project, assistant, task or agent |

## `media_links_show`

List media items linked to a chat, project, assistant, task or agent.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `targetId` | `string` | sim | - | - | id of the target |
| `targetType` | `string` | sim | - | - | chat, project, assistant, task or agent |

## `media_list`

List logos, screenshots, images, audio, video and PDFs in the Mídias library with optional text, tag, kind and space filters.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `kind` | `string` | não | - | - | image, video, audio or document |
| `q` | `string` | não | - | - | search text in name, description and tags |
| `scope` | `string` | não | - | - | all, global or space |
| `spaceId` | `string` | não | - | - | filter by space id (also includes global media) |
| `tag` | `string` | não | - | - | filter by tag |

## `media_remove`

Remove a media item. If linked anywhere, returns in-use until confirm is true.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `confirm` | `boolean` | não | - | - | confirm removal when the media item is currently linked |
| `id` | `string` | sim | - | - | media item id |

## `media_replace`

Replace the file of an existing media item from a local path, keeping its id, name, description, tags and links.

**Acesso:** apenas na máquina (stdio). Motivo: reads any file of this computer by its path.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `filePath` | `string` | sim | - | - | absolute path of the replacement local PNG, JPEG, WebP, GIF, SVG, PDF, MP4, WebM, MP3 or WAV file |
| `id` | `string` | sim | - | - | media item id |

## `media_show`

Return metadata, local path and current usage of one media item.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `id` | `string` | sim | - | - | media item id |

## `media_unlink`

Unlink one media item from a chat, project, assistant, task or agent.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as |
| `mediaId` | `string` | sim | - | - | media item id |
| `targetId` | `string` | sim | - | - | id of the target |
| `targetType` | `string` | sim | - | - | chat, project, assistant, task or agent |

## `media_update`

Update name, description or tags of a media item, or change where it is valid (every space or one space) keeping its id and links.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `allSpaces` | `null \| boolean` | não | - | - | true makes the item valid in every space, keeping its id and links |
| `as` | `string` | não | - | - | username to act as |
| `description` | `null \| string` | não | - | - | new description |
| `id` | `string` | sim | - | - | media item id |
| `name` | `null \| string` | não | - | - | new name |
| `spaceId` | `null \| string` | não | - | - | space that keeps the item from now on, instead of allSpaces |
| `tags` | `null \| array<string>` | não | - | - | replacement tags |

