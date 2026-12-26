# MCP: `system`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **5**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `system_skills_check` | Apenas local (stdio) | Check the configured repository for system skill updates and optionally apply them. |
| `system_skills_list` | HTTP (`tasks:read`) e stdio | List built-in Agentfy system skills and their sync status for a space or the global scope. |
| `system_skills_settings` | HTTP (`install:read`, gestão) e stdio | Show the configured repository source, auto-update toggle, and check interval for system skills. |
| `system_skills_show` | HTTP (`tasks:read`) e stdio | Show metadata and full Markdown instructions of a built-in Agentfy system skill. |
| `system_skills_sync` | Apenas local (stdio) | Synchronize the built-in Agentfy system skills from the configured repository (with embedded fallback) into a space or the global scope. |

## `system_skills_check`

Check the configured repository for system skill updates and optionally apply them.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `apply` | `boolean` | não | - | - | apply updates even when auto_update is disabled |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `space` | `string` | não | - | - | space id; when empty, checks global system skills |

## `system_skills_list`

List built-in Agentfy system skills and their sync status for a space or the global scope.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `space` | `string` | não | - | - | space id; when empty, inspects global system skills |

## `system_skills_settings`

Show the configured repository source, auto-update toggle, and check interval for system skills.

**Acesso:** responde por HTTP com permissão `install:read` (apenas donos e administradores) e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

## `system_skills_show`

Show metadata and full Markdown instructions of a built-in Agentfy system skill.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `name` | `string` | sim | - | - | built-in system skill name (e.g. agentfy, agentfy-artifacts) |

## `system_skills_sync`

Synchronize the built-in Agentfy system skills from the configured repository (with embedded fallback) into a space or the global scope.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `space` | `string` | não | - | - | space id; when empty, synchronizes global system skills |

