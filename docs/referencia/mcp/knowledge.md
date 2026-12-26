# MCP: `knowledge`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **24**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `knowledge_about_dismiss` | HTTP (`tasks:write`) e stdio | Skip the invitation to write the about of a space, or show it again. |
| `knowledge_about_get` | HTTP (`tasks:read`) e stdio | Read the item that tells what a space is about (a company, a project or a person), with the answers it was written from. The AI reads this item in every work of the space. |
| `knowledge_about_remove` | HTTP (`tasks:write`) e stdio | Delete the item that tells what a space is about, and its answers. |
| `knowledge_about_set` | HTTP (`tasks:write`) e stdio | Write the item that tells what a space is about, from the answers. An answer that is left out stays as it is. Propose the change to the person first: an agent in the middle of a work cannot save it. |
| `knowledge_agent_link` | Apenas local (stdio) | Link items, bases or kits to an agent, which receives them in every work, or take them out. For owners and administrators. |
| `knowledge_always_list` | HTTP (`tasks:read`) e stdio | List the items of knowledge that the AI reads in every work of a space, with the limits. |
| `knowledge_always_set` | HTTP (`tasks:write`) e stdio | Make the AI read an item of the folder of a space in every work there, or stop. Only items in the format of knowledge can be marked. |
| `knowledge_draft` | HTTP (`tasks:write`) e stdio | Turn a conversation, a project, an assistant, a task, an artifact or a text into a draft with the raw text. Write the parts and call knowledge_save with draftId. Nothing becomes knowledge before that. |
| `knowledge_drafts_discard` | HTTP (`tasks:write`) e stdio | Throw a draft away. What it came from stays. |
| `knowledge_drafts_list` | HTTP (`tasks:read`) e stdio | List the drafts of the person, which wait for a review. |
| `knowledge_drafts_show` | HTTP (`tasks:read`) e stdio | Return one draft with its parts, its raw text and its warnings. |
| `knowledge_index_rebuild` | HTTP (`tasks:write`) e stdio | Rebuild the local knowledge search index for a space. |
| `knowledge_index_status` | HTTP (`tasks:read`) e stdio | Show the local knowledge search index status for a space. |
| `knowledge_link` | HTTP (`tasks:write`) e stdio | Link items, bases or kits to a task, a conversation, a project or an assistant, and leave what is already linked. |
| `knowledge_list` | HTTP (`tasks:read`) e stdio | List the items of knowledge of a space, with the summary and the tags of each one, and notices about raw texts that lost their item. |
| `knowledge_move` | HTTP (`tasks:write`) e stdio | Move an item to another base, or between a base and the folder of a space, in one change: the file keeps its name, the raw text goes with it and the links follow. A name that is taken in the destination is refused. |
| `knowledge_preview` | HTTP (`tasks:read`) e stdio | Return the text that the AI receives about the linked knowledge. |
| `knowledge_remove` | HTTP (`tasks:write`) e stdio | Delete a knowledge item and optionally remove its document from Google Acervo in one operation. If Google fails, the local item is kept. |
| `knowledge_save` | HTTP (`tasks:write`) e stdio | Save an item of knowledge, from a draft or from its parts. The raw text goes to a .raw.md file next to the item. |
| `knowledge_search` | HTTP (`tasks:read`) e stdio | Search the local SQLite FTS5 knowledge index of a space without internet or external API keys. |
| `knowledge_show` | HTTP (`tasks:read`) e stdio | Return one item with its parts. Read the summary and the content first; the raw text is only for a missing detail. |
| `knowledge_suggest_get` | HTTP (`tasks:read`) e stdio | Show automatic knowledge suggestion settings for a space or work item. |
| `knowledge_suggest_set` | HTTP (`tasks:write`) e stdio | Turn automatic knowledge suggestions on or off for a space or work item. |
| `knowledge_unlink` | HTTP (`tasks:write`) e stdio | Take items, bases or kits out of a task, a conversation, a project or an assistant, and leave the rest. No file is erased. |

## `knowledge_about_dismiss`

Skip the invitation to write the about of a space, or show it again.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `dismissed` | `boolean` | sim | - | - | true to skip the invitation, false to show it again |
| `spaceId` | `string` | sim | - | - | space id |

## `knowledge_about_get`

Read the item that tells what a space is about (a company, a project or a person), with the answers it was written from. The AI reads this item in every work of the space.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `spaceId` | `string` | sim | - | - | space id |

## `knowledge_about_remove`

Delete the item that tells what a space is about, and its answers.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `spaceId` | `string` | sim | - | - | space id |

## `knowledge_about_set`

Write the item that tells what a space is about, from the answers. An answer that is left out stays as it is. Propose the change to the person first: an agent in the middle of a work cannot save it.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `audience` | `null \| string` | não | - | - | for whom, up to 400 letters |
| `avoid` | `null \| string` | não | - | - | what the AI must never do or say, up to 400 letters |
| `kind` | `null \| string` | não | - | - | what the space is for: company, project or personal |
| `links` | `null \| string` | não | - | - | site and social networks, up to 600 letters |
| `name` | `null \| string` | não | - | - | name of the company, of the project or of the person |
| `offer` | `null \| string` | não | - | - | what it does and what it sells, up to 600 letters |
| `spaceId` | `string` | sim | - | - | space id |
| `tone` | `null \| string` | não | - | - | how to talk: close, professional, technical or other |
| `toneOther` | `null \| string` | não | - | - | how to talk in the person's words, with tone other, up to 200 letters |

## `knowledge_agent_link`

Link items, bases or kits to an agent, which receives them in every work, or take them out. For owners and administrators.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agentId` | `string` | sim | - | - | id or handle of the agent |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `baseIds` | `null \| array<string>` | não | - | - | ids of whole bases |
| `items` | `null \| array<object>` | não | - | - | single items |
| `items[].baseId` | `string` | sim | - | - | id of the base, or space:<space id> for the folder of a space |
| `items[].path` | `string` | sim | - | - | path of the file in the base |
| `kitIds` | `null \| array<string>` | não | - | - | ids of knowledge kits |
| `remove` | `boolean` | não | - | - | take these out instead of linking them |

## `knowledge_always_list`

List the items of knowledge that the AI reads in every work of a space, with the limits.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `spaceId` | `string` | sim | - | - | space id |

## `knowledge_always_set`

Make the AI read an item of the folder of a space in every work there, or stop. Only items in the format of knowledge can be marked.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `always` | `boolean` | sim | - | - | true to make the AI read it in every work, false to stop |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `baseId` | `string` | sim | - | - | the folder of the space, as space:<space id> |
| `path` | `string` | sim | - | - | path of the item in the folder conhecimento/ |

## `knowledge_draft`

Turn a conversation, a project, an assistant, a task, an artifact or a text into a draft with the raw text. Write the parts and call knowledge_save with draftId. Nothing becomes knowledge before that.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `originId` | `string` | não | - | - | id of the origin; not for text |
| `originType` | `string` | sim | - | - | chat, project, assistant, task, artifact or text |
| `refine` | `boolean` | não | - | - | open another AI program to write the parts, which takes minutes; leave it out to write them yourself |
| `spaceId` | `string` | não | - | - | space of the item; the one of the origin when empty |
| `text` | `string` | não | - | - | the text, when the origin is text |
| `title` | `string` | não | - | - | title of the item |

## `knowledge_drafts_discard`

Throw a draft away. What it came from stays.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** alteração destrutiva.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the draft |

## `knowledge_drafts_list`

List the drafts of the person, which wait for a review.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `spaceId` | `string` | não | - | - | only of this space |

## `knowledge_drafts_show`

Return one draft with its parts, its raw text and its warnings.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the draft |

## `knowledge_index_rebuild`

Rebuild the local knowledge search index for a space.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `spaceId` | `string` | sim | - | - | space id |

## `knowledge_index_status`

Show the local knowledge search index status for a space.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `spaceId` | `string` | sim | - | - | space id |

## `knowledge_link`

Link items, bases or kits to a task, a conversation, a project or an assistant, and leave what is already linked.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `baseIds` | `null \| array<string>` | não | - | - | ids of whole bases |
| `items` | `null \| array<object>` | não | - | - | single items |
| `items[].baseId` | `string` | sim | - | - | id of the base, or space:<space id> for the folder of a space |
| `items[].path` | `string` | sim | - | - | path of the file in the base |
| `kitIds` | `null \| array<string>` | não | - | - | ids of knowledge kits |
| `targetId` | `string` | sim | - | - | id of the target |
| `targetType` | `string` | sim | - | - | task, chat, project or assistant |

## `knowledge_list`

List the items of knowledge of a space, with the summary and the tags of each one, and notices about raw texts that lost their item.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `query` | `string` | não | - | - | words to find in the title, the summary, the tags and the text |
| `spaceId` | `string` | sim | - | - | space of the items |
| `tag` | `string` | não | - | - | only with this tag |

## `knowledge_move`

Move an item to another base, or between a base and the folder of a space, in one change: the file keeps its name, the raw text goes with it and the links follow. A name that is taken in the destination is refused.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `baseId` | `string` | sim | - | - | base id where the item is now; space:<space id> is the folder of a space |
| `path` | `string` | sim | - | - | path of the item in that base |
| `toBaseId` | `string` | sim | - | - | base id of the destination; space:<space id> is the folder of a space |

## `knowledge_preview`

Return the text that the AI receives about the linked knowledge.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `spaceId` | `string` | não | - | - | space of the work; required for an agent |
| `targetId` | `string` | sim | - | - | id of the target |
| `targetType` | `string` | sim | - | - | task, agent, chat, project or assistant |

## `knowledge_remove`

Delete a knowledge item and optionally remove its document from Google Acervo in one operation. If Google fails, the local item is kept.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** alteração destrutiva.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `baseId` | `string` | sim | - | - | id of the base, or space:<space id> for the folder of a space |
| `deleteFromAcervo` | `boolean` | não | - | - | also delete the document from Google Acervo; if Google fails, the local item is kept |
| `path` | `string` | sim | - | - | path of the file in the base |

## `knowledge_save`

Save an item of knowledge, from a draft or from its parts. The raw text goes to a .raw.md file next to the item.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `baseId` | `string` | não | - | - | keep it in this base, instead of a space |
| `content` | `string` | não | - | - | part Conteúdo, in Markdown |
| `draftId` | `string` | não | - | - | draft that this item comes from; brings the space, the origin and the raw text, and is discarded after |
| `links` | `string` | não | - | - | part Links, in Markdown |
| `overview` | `string` | não | - | - | part Resumo: what this is and when to use it |
| `path` | `string` | não | - | - | name of the file; made from the title when empty |
| `questions` | `string` | não | - | - | part Perguntas e respostas, in Markdown |
| `raw` | `string` | não | - | - | original material without any edition, kept in the .raw.md file next to the item |
| `replace` | `boolean` | não | - | - | exchange the file that has this name |
| `spaceId` | `string` | não | - | - | keep it in the folder conhecimento/ of this space |
| `summary` | `string` | não | - | - | one line for the lists |
| `tags` | `null \| array<string>` | não | - | - | short words to find it later |
| `title` | `string` | não | - | - | title; the one of the draft when empty |
| `version` | `string` | não | - | - | version that was opened; refused when the file changed |

## `knowledge_search`

Search the local SQLite FTS5 knowledge index of a space without internet or external API keys.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `limit` | `integer` | não | - | - | maximum results (1-50) |
| `query` | `string` | sim | - | - | words or question to search in the local knowledge index |
| `spaceId` | `string` | sim | - | - | space to search |
| `tags` | `null \| array<string>` | não | - | - | optional tags that every result must have |

## `knowledge_show`

Return one item with its parts. Read the summary and the content first; the raw text is only for a missing detail.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `baseId` | `string` | sim | - | - | id of the base, or space:<space id> for the folder of a space |
| `includeRaw` | `boolean` | não | - | - | bring the raw text too; only when a detail is missing from the item |
| `path` | `string` | sim | - | - | path of the file in the base |

## `knowledge_suggest_get`

Show automatic knowledge suggestion settings for a space or work item.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `spaceId` | `string` | sim | - | - | space id |
| `targetId` | `string` | não | - | - | optional work item id |
| `targetType` | `string` | não | - | - | optional work type: chat, project, assistant or task |

## `knowledge_suggest_set`

Turn automatic knowledge suggestions on or off for a space or work item.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `enabled` | `null \| boolean` | não | - | - | true to enable, false to disable; omit with a target to clear the override |
| `spaceId` | `string` | sim | - | - | space id |
| `targetId` | `string` | não | - | - | optional work item id |
| `targetType` | `string` | não | - | - | optional work type: chat, project, assistant or task |

## `knowledge_unlink`

Take items, bases or kits out of a task, a conversation, a project or an assistant, and leave the rest. No file is erased.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `baseIds` | `null \| array<string>` | não | - | - | ids of whole bases |
| `items` | `null \| array<object>` | não | - | - | single items |
| `items[].baseId` | `string` | sim | - | - | id of the base, or space:<space id> for the folder of a space |
| `items[].path` | `string` | sim | - | - | path of the file in the base |
| `kitIds` | `null \| array<string>` | não | - | - | ids of knowledge kits |
| `targetId` | `string` | sim | - | - | id of the target |
| `targetType` | `string` | sim | - | - | task, chat, project or assistant |

