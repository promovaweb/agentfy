# MCP: `spaces`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **8**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `spaces_create` | Apenas local (stdio) | Register a space with a name and a root folder, creating the folder when missing. Only for owners and administrators. |
| `spaces_folder_recreate` | Apenas local (stdio) | Create again, empty, the root folder of a space when it is gone from the disk. An existing folder stays as it is. Only for owners and administrators. |
| `spaces_knowledge` | HTTP (`spaces:read`) e stdio | Return the path, status, file count and total size of a space's conhecimento/ reference folder. |
| `spaces_list` | HTTP (`spaces:read`) e stdio | List the spaces the user may see, with the root folder and how many terminals are open in Herdr. Without Herdr, "herdr" is "unavailable". |
| `spaces_members_set` | Apenas local (stdio) | Replace the whole list of members of a space. Only for owners and administrators. |
| `spaces_open` | Apenas local (stdio) | Open a new terminal in Herdr, in the root folder of the space. |
| `spaces_show` | HTTP (`spaces:read`) e stdio | Return one space by id, with its live state in Herdr and on the disk. |
| `spaces_update` | Apenas local (stdio) | Change only the fields that you send: the name, the root folder or whether new tasks start from zero. Only for owners and administrators. |

## `spaces_create`

Register a space with a name and a root folder, creating the folder when missing. Only for owners and administrators.

**Acesso:** apenas na máquina (stdio). Motivo: opens or changes folders of this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `herdrSpaceId` | `string` | não | - | - | id of a space open in Herdr to adopt |
| `name` | `string` | sim | - | - | name of the space |
| `rootPath` | `string` | sim | - | - | absolute path of the root folder, created when missing |

## `spaces_folder_recreate`

Create again, empty, the root folder of a space when it is gone from the disk. An existing folder stays as it is. Only for owners and administrators.

**Acesso:** apenas na máquina (stdio). Motivo: opens or changes folders of this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the space |

## `spaces_knowledge`

Return the path, status, file count and total size of a space's conhecimento/ reference folder.

**Acesso:** responde por HTTP com permissão `spaces:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the space |

## `spaces_list`

List the spaces the user may see, with the root folder and how many terminals are open in Herdr. Without Herdr, "herdr" is "unavailable".

**Acesso:** responde por HTTP com permissão `spaces:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `archived` | `boolean` | não | - | - | list the archived spaces instead of the active ones |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

## `spaces_members_set`

Replace the whole list of members of a space. Only for owners and administrators.

**Acesso:** apenas na máquina (stdio). Motivo: gives people access to this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the space |
| `userIds` | `null \| array<integer>` | sim | - | - | ids of all the members; an empty list removes everybody |

## `spaces_open`

Open a new terminal in Herdr, in the root folder of the space.

**Acesso:** apenas na máquina (stdio). Motivo: writing in a terminal is using the computer.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the space |

## `spaces_show`

Return one space by id, with its live state in Herdr and on the disk.

**Acesso:** responde por HTTP com permissão `spaces:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the space |

## `spaces_update`

Change only the fields that you send: the name, the root folder or whether new tasks start from zero. Only for owners and administrators.

**Acesso:** apenas na máquina (stdio). Motivo: opens or changes folders of this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `freshTasks` | `null \| boolean` | não | - | - | whether new tasks start from zero, without looking at what other tasks did |
| `id` | `string` | sim | - | - | id of the space |
| `name` | `null \| string` | não | - | - | new name |
| `rootPath` | `null \| string` | não | - | - | absolute path of the new root folder; the old one stays on the disk |
| `taskFolders` | `null \| boolean` | não | - | - | obsolete and ignored: every task has its own folder |

