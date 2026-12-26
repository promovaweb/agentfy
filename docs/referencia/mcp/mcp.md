# MCP: `mcp`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **7**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `mcp_config_apply` | Apenas local (stdio) | Write the files of the AI programs that are not up to date, after a copy of each one. |
| `mcp_config_diff` | HTTP (`tasks:read`) e stdio | Tell which files the next apply would write, without writing them. |
| `mcp_config_import` | Apenas local (stdio) | Register the MCP servers that are already in the files of the AI programs. A key in clear goes to the vault and is not shown. |
| `mcp_config_list` | HTTP (`tasks:read`) e stdio | List the MCP servers of a space or of every space, and the state of the file of each AI program. |
| `mcp_config_remove` | Apenas local (stdio) | Remove an MCP server and its keys. It leaves the files with mcp_config_apply. |
| `mcp_config_show` | HTTP (`tasks:read`) e stdio | Show one MCP server. A secret variable only tells whether it has a value. |
| `mcp_config_upsert` | Apenas local (stdio) | Register an MCP server, or change one with the same name. The files change only with mcp_config_apply. Never send the value of a key: name it in secretEnv. |

## `mcp_config_apply`

Write the files of the AI programs that are not up to date, after a copy of each one.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** alteração destrutiva.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `clis` | `null \| array<string>` | não | - | - | write only the files of these programs |
| `force` | `boolean` | não | - | - | also write invalid files and files changed outside Agentfy; only after the person agrees |
| `global` | `boolean` | não | - | - | true for the servers of every space |
| `space` | `string` | não | - | - | space id; give it or global |

## `mcp_config_diff`

Tell which files the next apply would write, without writing them.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `global` | `boolean` | não | - | - | true for the servers of every space |
| `space` | `string` | não | - | - | space id; give it or global |

## `mcp_config_import`

Register the MCP servers that are already in the files of the AI programs. A key in clear goes to the vault and is not shown.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `force` | `boolean` | não | - | - | also change servers registered with other data; only after the person agrees |
| `global` | `boolean` | não | - | - | true for the servers of every space |
| `space` | `string` | não | - | - | space id; give it or global |

## `mcp_config_list`

List the MCP servers of a space or of every space, and the state of the file of each AI program.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `global` | `boolean` | não | - | - | true for the servers of every space |
| `space` | `string` | não | - | - | space id; give it or global |

## `mcp_config_remove`

Remove an MCP server and its keys. It leaves the files with mcp_config_apply.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** alteração destrutiva.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `global` | `boolean` | não | - | - | true for the servers of every space |
| `name` | `string` | sim | - | - | id or technical name of the server |
| `space` | `string` | não | - | - | space id; give it or global |

## `mcp_config_show`

Show one MCP server. A secret variable only tells whether it has a value.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `global` | `boolean` | não | - | - | true for the servers of every space |
| `name` | `string` | sim | - | - | id or technical name of the server |
| `space` | `string` | não | - | - | space id; give it or global |

## `mcp_config_upsert`

Register an MCP server, or change one with the same name. The files change only with mcp_config_apply. Never send the value of a key: name it in secretEnv.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `args` | `null \| array<string>` | não | - | - | arguments of the command |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `clis` | `null \| array<string>` | não | - | - | AI programs that use it: claude-code, codex, opencode, antigravity-cli; all of them for a new server |
| `command` | `string` | não | - | - | command of a local server |
| `description` | `string` | não | - | - | what it is for |
| `env` | `object<string, string>` | não | - | - | variables that are not secrets |
| `global` | `boolean` | não | - | - | true for the servers of every space |
| `kind` | `string` | não | - | - | local or remote |
| `name` | `string` | sim | - | - | technical name; an existing one is changed, and what is not given stays |
| `secretEnv` | `null \| array<string>` | não | - | - | names of the secret variables, never the values: a person gives them in the page or with agentfy mcp-config update --secret-env NAME --stdin |
| `space` | `string` | não | - | - | space id; give it or global |
| `title` | `string` | não | - | - | name for people |
| `unsetEnv` | `null \| array<string>` | não | - | - | names of the variables to remove |
| `url` | `string` | não | - | - | address of a remote server |

