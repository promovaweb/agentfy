# MCP: `catalog`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **11**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `catalog_agents_install` | Apenas local (stdio) | Hire a new agent from the public catalog. |
| `catalog_agents_list` | HTTP (`tasks:read`) e stdio | List agents from the public catalog, with optional area and text filters. |
| `catalog_agents_show` | HTTP (`tasks:read`) e stdio | Return full metadata and agent sheet for one catalog agent. |
| `catalog_agents_update` | Apenas local (stdio) | Preview (dryRun=true) or apply a catalog agent update to an existing hired agent. |
| `catalog_artifacts_install` | Apenas local (stdio) | Install a dynamic artifact kind from the public catalog. |
| `catalog_artifacts_list` | HTTP (`tasks:read`) e stdio | List artifact kinds available in the public catalog. |
| `catalog_artifacts_remove` | Apenas local (stdio) | Uninstall a dynamically installed artifact kind (built-in kinds cannot be removed). |
| `catalog_artifacts_show` | HTTP (`tasks:read`) e stdio | Return metadata, instructions, template and preview HTML for one catalog artifact kind. |
| `catalog_artifacts_update` | Apenas local (stdio) | Update an installed artifact kind to the latest catalog version. |
| `catalog_history` | HTTP (`install:read`, gestão) e stdio | List catalog installations, updates and removals. |
| `catalog_settings` | HTTP (`install:read`, gestão) e stdio | Return the configured public catalog base URL, cache refresh interval and timeout. |

## `catalog_agents_install`

Hire a new agent from the public catalog.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `area` | `string` | sim | - | - | agent area |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `refresh` | `boolean` | não | - | - | force remote refresh |
| `slug` | `string` | sim | - | - | agent slug |

## `catalog_agents_list`

List agents from the public catalog, with optional area and text filters.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `area` | `string` | não | - | - | filter by area (content, marketing, support, sales, sites, reports, admin, code, social, video, design, finance, legal, people, product, success, management, mentors, tools, integrations) |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `query` | `string` | não | - | - | search text |
| `refresh` | `boolean` | não | - | - | force remote refresh |

## `catalog_agents_show`

Return full metadata and agent sheet for one catalog agent.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `area` | `string` | sim | - | - | agent area |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `refresh` | `boolean` | não | - | - | force remote refresh |
| `slug` | `string` | sim | - | - | agent slug |

## `catalog_agents_update`

Preview (dryRun=true) or apply a catalog agent update to an existing hired agent.

**Acesso:** apenas na máquina (stdio). Motivo: changes the instructions that the agents of this server receive.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `area` | `string` | sim | - | - | agent area |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `collaboratorId` | `string` | sim | - | - | id or handle of the hired agent |
| `dryRun` | `boolean` | não | - | - | preview differences without saving |
| `slug` | `string` | sim | - | - | agent slug |

## `catalog_artifacts_install`

Install a dynamic artifact kind from the public catalog.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `refresh` | `boolean` | não | - | - | force remote refresh |
| `slug` | `string` | sim | - | - | artifact kind slug |

## `catalog_artifacts_list`

List artifact kinds available in the public catalog.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `category` | `string` | não | - | - | filter by category (read, see, show, check) |
| `query` | `string` | não | - | - | search text |
| `refresh` | `boolean` | não | - | - | force remote refresh |

## `catalog_artifacts_remove`

Uninstall a dynamically installed artifact kind (built-in kinds cannot be removed).

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `refresh` | `boolean` | não | - | - | force remote refresh |
| `slug` | `string` | sim | - | - | artifact kind slug |

## `catalog_artifacts_show`

Return metadata, instructions, template and preview HTML for one catalog artifact kind.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `refresh` | `boolean` | não | - | - | force remote refresh |
| `slug` | `string` | sim | - | - | artifact kind slug |

## `catalog_artifacts_update`

Update an installed artifact kind to the latest catalog version.

**Acesso:** apenas na máquina (stdio). Motivo: chooses what runs on this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `refresh` | `boolean` | não | - | - | force remote refresh |
| `slug` | `string` | sim | - | - | artifact kind slug |

## `catalog_history`

List catalog installations, updates and removals.

**Acesso:** responde por HTTP com permissão `install:read` (apenas donos e administradores) e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `limit` | `integer` | não | - | - | maximum entries to return (default 50) |

## `catalog_settings`

Return the configured public catalog base URL, cache refresh interval and timeout.

**Acesso:** responde por HTTP com permissão `install:read` (apenas donos e administradores) e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

