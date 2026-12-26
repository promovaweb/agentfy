# MCP: `skills`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **13**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `skills_batch_status` | HTTP (`tasks:read`) e stdio | Return the current per-item status of a background skill batch installation. |
| `skills_catalog` | HTTP (`tasks:read`) e stdio | List curated recommended skills with optional filters by category, query, helpsWith, or recommendedOnly. |
| `skills_check` | Apenas local (stdio) | Check installed third-party skills for newer versions in an isolated temporary folder without altering installed files, or inspect last check status. |
| `skills_clis_set` | Apenas local (stdio) | Enable or disable individual AI programs for an installed skill. |
| `skills_history` | HTTP (`tasks:read`) e stdio | Return recent skill preview, install, update, and remove operations for a scope. |
| `skills_install` | Apenas local (stdio) | Install one or more skills from a validated GitHub repository or https:// URL. |
| `skills_install_batch` | Apenas local (stdio) | Enqueue a background batch installation of multiple skills (from catalog IDs or pasted sources), grouped by repository. |
| `skills_list` | HTTP (`tasks:read`) e stdio | List installed skills and built-in system skills for a space or for the global scope. |
| `skills_preview` | Apenas local (stdio) | Run npx skills add <source> --list to preview available skills without modifying files. |
| `skills_remove` | Apenas local (stdio) | Remove a third-party skill from a space or global scope. Built-in system skills cannot be removed. |
| `skills_show` | HTTP (`tasks:read`) e stdio | Return detailed metadata for one installed skill and optionally its SKILL.md content. |
| `skills_suggest` | HTTP (`tasks:read`) e stdio | List global and space skills combined (name, short description, scope, and CLIs) for a space without writing or syncing. |
| `skills_update` | Apenas local (stdio) | Update one, several, or all installed skills in a space or global scope. |

## `skills_batch_status`

Return the current per-item status of a background skill batch installation.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `batchId` | `string` | sim | - | - | batch job id returned by skills_install_batch |
| `space` | `string` | não | - | - | space id; when empty, targets global scope |

## `skills_catalog`

List curated recommended skills with optional filters by category, query, helpsWith, or recommendedOnly.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `category` | `string` | não | - | - | optional category filter |
| `helpsWith` | `string` | não | - | - | optional area filter: artifacts, content, or work |
| `query` | `string` | não | - | - | optional search query |
| `recommendedOnly` | `boolean` | não | - | - | when true, returns only starter recommended skills |

## `skills_check`

Check installed third-party skills for newer versions in an isolated temporary folder without altering installed files, or inspect last check status.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `space` | `string` | não | - | - | space id; when empty, targets global scope |
| `statusOnly` | `boolean` | não | - | - | when true, returns last check status without running a new check |

## `skills_clis_set`

Enable or disable individual AI programs for an installed skill.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `clis` | `null \| array<string>` | sim | - | - | enabled AI program IDs |
| `name` | `string` | sim | - | - | installed skill slug |
| `space` | `string` | não | - | - | space id; when empty, targets global scope |

## `skills_history`

Return recent skill preview, install, update, and remove operations for a scope.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `limit` | `integer` | não | - | - | maximum number of recent operations (default 50) |
| `space` | `string` | não | - | - | space id; when empty, targets global scope |

## `skills_install`

Install one or more skills from a validated GitHub repository or https:// URL.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `clis` | `null \| array<string>` | não | - | - | target AI program IDs; defaults to all four built-in CLIs |
| `description` | `string` | não | - | - | optional description |
| `skill` | `string` | não | - | - | specific skill slug inside the repository |
| `source` | `string` | sim | - | - | GitHub owner/repo or https:// URL |
| `space` | `string` | não | - | - | space id; when empty, installs globally |
| `title` | `string` | não | - | - | optional friendly title |

## `skills_install_batch`

Enqueue a background batch installation of multiple skills (from catalog IDs or pasted sources), grouped by repository.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `clis` | `null \| array<string>` | não | - | - | target AI program IDs; defaults to all four built-in CLIs |
| `items` | `null \| array<object>` | sim | - | - | skills to install (by catalogId or pasted source) |
| `items[].catalogId` | `string` | não | - | - | id of a curated skill from skills_catalog |
| `items[].skill` | `string` | não | - | - | optional specific skill slug inside the repository |
| `items[].source` | `string` | não | - | - | GitHub owner/repo, owner/repo@skill, https:// URL, or npx skills add command |
| `space` | `string` | não | - | - | space id; when empty, installs globally |
| `wait` | `boolean` | não | - | - | when true, waits until the batch finishes before returning |

## `skills_list`

List installed skills and built-in system skills for a space or for the global scope.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `space` | `string` | não | - | - | space id; when empty, lists global skills |

## `skills_preview`

Run npx skills add <source> --list to preview available skills without modifying files.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `clis` | `null \| array<string>` | não | - | - | target AI program IDs |
| `source` | `string` | sim | - | - | GitHub owner/repo or https:// URL to inspect |
| `space` | `string` | não | - | - | space id; when empty, targets global scope |

## `skills_remove`

Remove a third-party skill from a space or global scope. Built-in system skills cannot be removed.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** alteração destrutiva.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `name` | `string` | sim | - | - | installed third-party skill slug to remove |
| `space` | `string` | não | - | - | space id; when empty, removes from global scope |

## `skills_show`

Return detailed metadata for one installed skill and optionally its SKILL.md content.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `includeContent` | `boolean` | não | - | - | when true, includes the raw SKILL.md content |
| `name` | `string` | sim | - | - | installed skill slug |
| `space` | `string` | não | - | - | space id; when empty, targets global scope |

## `skills_suggest`

List global and space skills combined (name, short description, scope, and CLIs) for a space without writing or syncing.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `space` | `string` | sim | - | - | space id to suggest global and space skills for |

## `skills_update`

Update one, several, or all installed skills in a space or global scope.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `names` | `null \| array<string>` | não | - | - | skill names to update; empty updates all |
| `space` | `string` | não | - | - | space id; when empty, updates global skills |

