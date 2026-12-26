# MCP: `kits`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **5**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `kits_create` | Apenas local (stdio) | Create a reference kit with relative file paths inside an active space. |
| `kits_delete` | Apenas local (stdio) | Delete a reference kit without removing any files from the disk. |
| `kits_list` | HTTP (`tasks:read`) e stdio | List the reference kits of a space. |
| `kits_show` | HTTP (`tasks:read`) e stdio | Return one reference kit with its files, missing indicators and tasks using it. |
| `kits_update` | Apenas local (stdio) | Update the metadata or file list of a reference kit in an active space. |

## `kits_create`

Create a reference kit with relative file paths inside an active space.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `description` | `string` | não | - | - | optional description of when to use the kit |
| `files` | `null \| array<string>` | sim | - | - | relative file paths inside the space root |
| `name` | `string` | sim | - | - | name of the kit |
| `spaceId` | `string` | sim | - | - | id of the space |
| `tone` | `string` | não | - | - | optional icon tone |

## `kits_delete`

Delete a reference kit without removing any files from the disk.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the kit |

## `kits_list`

List the reference kits of a space.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `spaceId` | `string` | sim | - | - | id of the space |

## `kits_show`

Return one reference kit with its files, missing indicators and tasks using it.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the kit |

## `kits_update`

Update the metadata or file list of a reference kit in an active space.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `description` | `null \| string` | não | - | - | updated description |
| `files` | `null \| array<string>` | não | - | - | replacement list of relative file paths |
| `id` | `string` | sim | - | - | id of the kit |
| `name` | `null \| string` | não | - | - | updated name |
| `tone` | `null \| string` | não | - | - | updated icon tone |

