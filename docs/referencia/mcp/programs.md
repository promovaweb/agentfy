# MCP: `programs`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **6**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `programs_create` | Apenas local (stdio) | Register a program that tasks may use. Agentfy will run its command on this machine. Only owners and administrators. |
| `programs_list` | HTTP (`tasks:read`) e stdio | List the AI programs that may work on a task: the ready ones, in the order the system prefers them, and the registered ones. Each has the intelligence or the models and the effort that it offers, and whether it is installed. |
| `programs_preview` | Apenas local (stdio) | Return the command that Agentfy would run for a program, without saving or running it. |
| `programs_remove` | Apenas local (stdio) | Take a registered program out of the catalog. Finished tasks keep its name; idle ones need another program before they run. |
| `programs_show` | HTTP (`tasks:read`) e stdio | Return one program by id, also one that left the catalog. |
| `programs_update` | Apenas local (stdio) | Change only the fields that you send in a registered program. With updatedAt, a program that changed meanwhile is refused with program-changed. A run already open keeps its command. |

## `programs_create`

Register a program that tasks may use. Agentfy will run its command on this machine. Only owners and administrators.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `command` | `string` | sim | - | - | command that opens the program ready to work without asking for permission; no shell reads it, and it must not have a key |
| `delivery` | `string` | não | - | - | how the request arrives: typed after the program opens (default), argument with the path of a file, or file as the standard input |
| `description` | `string` | não | - | - | what the program is good for, up to 200 characters |
| `effortFlag` | `string` | não | - | - | option of the effort, with {effort}; goes with effortLevels |
| `effortLevels` | `null \| array<string>` | não | - | - | levels that the program accepts: low, medium, high, max |
| `label` | `string` | sim | - | - | name, as the tasks show it, up to 40 characters |
| `modelFlag` | `string` | não | - | - | option of the model, with {model}; goes with models |
| `models` | `null \| array<string>` | não | - | - | names of the models; the first one is the default |

## `programs_list`

List the AI programs that may work on a task: the ready ones, in the order the system prefers them, and the registered ones. Each has the intelligence or the models and the effort that it offers, and whether it is installed.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

## `programs_preview`

Return the command that Agentfy would run for a program, without saving or running it.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `command` | `string` | sim | - | - | command that opens the program |
| `effortFlag` | `string` | não | - | - | option of the effort, with {effort} |
| `effortLevels` | `null \| array<string>` | não | - | - | levels that the program accepts: low, medium, high, max |
| `modelFlag` | `string` | não | - | - | option of the model, with {model} |
| `models` | `null \| array<string>` | não | - | - | names of the models |

## `programs_remove`

Take a registered program out of the catalog. Finished tasks keep its name; idle ones need another program before they run.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** alteração destrutiva.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the program, from programs_list |

## `programs_show`

Return one program by id, also one that left the catalog.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the program, from programs_list |

## `programs_update`

Change only the fields that you send in a registered program. With updatedAt, a program that changed meanwhile is refused with program-changed. A run already open keeps its command.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `command` | `null \| string` | não | - | - | command that opens the program ready to work without asking for permission |
| `delivery` | `null \| string` | não | - | - | how the request arrives: typed, file-arg or stdin |
| `description` | `null \| string` | não | - | - | what the program is good for, up to 200 characters |
| `effortFlag` | `null \| string` | não | - | - | option of the effort, with {effort}; goes with effortLevels |
| `effortLevels` | `null \| array<string>` | não | - | - | levels that the program accepts: low, medium, high, max |
| `id` | `string` | sim | - | - | id of a registered program |
| `label` | `null \| string` | não | - | - | display name shown in tasks, up to 40 characters |
| `modelFlag` | `null \| string` | não | - | - | option of the model, with {model}; goes with models |
| `models` | `null \| array<string>` | não | - | - | names of the models; the first one is the default |
| `updatedAt` | `null \| string` | não | - | - | last updated timestamp read by the caller; refuses the update if the program changed |

