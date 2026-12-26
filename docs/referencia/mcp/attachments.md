# MCP: `attachments`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **5**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `attachments_add` | Apenas local (stdio) | Save a copy of a local file in a task. Programs, scripts, keys and .env files are refused. |
| `attachments_list` | HTTP (`tasks:read`) e stdio | List the files of a task, with the local path of each one. A file with missing true is no longer on the disk. |
| `attachments_remove` | HTTP (`tasks:write`) e stdio | Delete an attachment and its file. It cannot be undone. |
| `attachments_send` | HTTP (`tasks:write`) e stdio | Send a saved file to the terminal where an agent works on the task. The attachment stays saved. |
| `attachments_show` | HTTP (`tasks:read`) e stdio | Return one attachment by id, with its local path. |

## `attachments_add`

Save a copy of a local file in a task. Programs, scripts, keys and .env files are refused.

**Acesso:** apenas na máquina (stdio). Motivo: reads any file of this computer by its path.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agent` | `string` | não | - | - | name of the agent that made the file |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `filePath` | `string` | sim | - | - | absolute path of a file on this machine |
| `taskId` | `string` | sim | - | - | id of the task |

## `attachments_list`

List the files of a task, with the local path of each one. A file with missing true is no longer on the disk.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `taskId` | `string` | sim | - | - | id of the task |

## `attachments_remove`

Delete an attachment and its file. It cannot be undone.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the attachment |

## `attachments_send`

Send a saved file to the terminal where an agent works on the task. The attachment stays saved.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the attachment |
| `message` | `string` | não | - | - | text for the agent, next to the path of the file |
| `notify` | `null \| boolean` | não | - | - | write the message and the path in the terminal; true when empty |

## `attachments_show`

Return one attachment by id, with its local path.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the attachment |

