# MCP: `artifacts`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **11**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `artifacts_adopt` | HTTP (`tasks:write`) e stdio | Publish an .html file that a run of the task left in its folder, as an artifact of the task. No agent is called. |
| `artifacts_cancel_request` | HTTP (`tasks:write`) e stdio | Give up a request for an artifact that nobody delivered. |
| `artifacts_create` | HTTP (`tasks:write`) e stdio | Publish a new page, one whole HTML file, in a task. The page opens isolated and without internet: it may only use data: images and the local files /artifact-runtime/tokens.css, tailwind.js, icons.js, charts.js and diagram.js. A page with a key or the content of a protected file is refused. |
| `artifacts_kinds` | HTTP (`tasks:read`) e stdio | List every available artifact kind (built-in and installed from the catalog) with title, description, icon, category, allowed /artifact-runtime/ files, instructions and template HTML. |
| `artifacts_list` | HTTP (`tasks:read`) e stdio | List the pages that agents made to show the results of the tasks, the last changed first. With a task, also the requests that wait and the .html files that are not artifacts yet. |
| `artifacts_remove` | HTTP (`tasks:write`) e stdio | Delete an artifact with every version. It cannot be undone. |
| `artifacts_request` | HTTP (`tasks:write`) e stdio | Ask the agent of a task for a page, or for a change in one. Without a kind and a text, the agent chooses what to show. Without an agent at work, one starts for the page. When it could not, the answer has a problem, and the same request again is a new try. |
| `artifacts_restore` | HTTP (`tasks:write`) e stdio | Publish an old version again, as the newest one. No version is lost. |
| `artifacts_show` | HTTP (`tasks:read`) e stdio | Return one artifact with its versions and, with includeHtml, the page. |
| `artifacts_update` | HTTP (`tasks:write`) e stdio | Publish a new version of an artifact, with the whole page or with pieces to replace, or change its title. The page opens isolated and without internet: it may only use data: images and the local files /artifact-runtime/tokens.css, tailwind.js, icons.js, charts.js and diagram.js. A page with a key or the content of a protected file is refused. |
| `artifacts_versions` | HTTP (`tasks:read`) e stdio | List the versions of an artifact, the first one first. |

## `artifacts_adopt`

Publish an .html file that a run of the task left in its folder, as an artifact of the task. No agent is called.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `path` | `string` | sim | - | - | the .html file, relative to the folder of the space, as artifacts_list shows in looseFiles |
| `taskId` | `string` | sim | - | - | id of the task |
| `title` | `string` | não | - | - | title that people read; the one of the page when empty |

## `artifacts_cancel_request`

Give up a request for an artifact that nobody delivered.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the request |

## `artifacts_create`

Publish a new page, one whole HTML file, in a task. The page opens isolated and without internet: it may only use data: images and the local files /artifact-runtime/tokens.css, tailwind.js, icons.js, charts.js and diagram.js. A page with a key or the content of a protected file is refused.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agent` | `string` | não | - | - | name of the agent that made it |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `description` | `string` | não | - | - | what the page shows, in one line |
| `html` | `string` | sim | - | - | the whole page, from <!doctype html> to </html> |
| `kind` | `string` | sim | - | - | report, panel, compare, slides, checklist, tool, gallery, email, social, document, print, cards, table, timeline or page |
| `note` | `string` | não | - | - | note of the first version |
| `requestId` | `string` | não | - | - | id of the request that it delivers |
| `slug` | `string` | sim | - | - | short name for the address: lowercase letters, numbers and hyphens |
| `taskId` | `string` | sim | - | - | id of the task |
| `title` | `string` | sim | - | - | title that people read |

## `artifacts_kinds`

List every available artifact kind (built-in and installed from the catalog) with title, description, icon, category, allowed /artifact-runtime/ files, instructions and template HTML.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

## `artifacts_list`

List the pages that agents made to show the results of the tasks, the last changed first. With a task, also the requests that wait and the .html files that are not artifacts yet.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `kind` | `string` | não | - | - | report, panel, compare, slides, checklist, tool, gallery, email, social, document, print, cards, table, timeline or page |
| `spaceId` | `string` | não | - | - | only of this space |
| `taskId` | `string` | não | - | - | only of this task, with the requests that wait |

## `artifacts_remove`

Delete an artifact with every version. It cannot be undone.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the artifact |

## `artifacts_request`

Ask the agent of a task for a page, or for a change in one. Without a kind and a text, the agent chooses what to show. Without an agent at work, one starts for the page. When it could not, the answer has a problem, and the same request again is a new try.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `artifactId` | `string` | não | - | - | artifact to change; empty asks for a new one |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `kind` | `string` | não | - | - | kind of a new artifact, or empty for the agent to choose: report, panel, compare, slides, checklist, tool, gallery, email, social, document, print, cards, table, timeline or page |
| `taskId` | `string` | sim | - | - | id of the task |
| `text` | `string` | não | - | - | what to show, or what to change; empty shows what the task already did |

## `artifacts_restore`

Publish an old version again, as the newest one. No version is lost.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the artifact |
| `version` | `integer` | sim | - | - | version to bring back |

## `artifacts_show`

Return one artifact with its versions and, with includeHtml, the page.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the artifact |
| `includeHtml` | `boolean` | não | - | - | bring the page too |
| `version` | `integer` | não | - | - | version of the page; the current one when empty |

## `artifacts_update`

Publish a new version of an artifact, with the whole page or with pieces to replace, or change its title. The page opens isolated and without internet: it may only use data: images and the local files /artifact-runtime/tokens.css, tailwind.js, icons.js, charts.js and diagram.js. A page with a key or the content of a protected file is refused.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agent` | `string` | não | - | - | name of the agent that made it |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `description` | `null \| string` | não | - | - | new description |
| `expectedVersion` | `integer` | sim | - | - | current version that you read; another one is refused |
| `html` | `null \| string` | não | - | - | the whole new page; do not send it with replace |
| `id` | `string` | sim | - | - | id of the artifact |
| `note` | `string` | não | - | - | what changed in this version |
| `replace` | `null \| array<object>` | não | - | - | pieces to replace; each old text must be in the page exactly once |
| `replace[].new` | `string` | sim | - | - | replacement text |
| `replace[].old` | `string` | sim | - | - | exact text to find in the page (must appear once) |
| `title` | `null \| string` | não | - | - | new title |

## `artifacts_versions`

List the versions of an artifact, the first one first.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the artifact |

