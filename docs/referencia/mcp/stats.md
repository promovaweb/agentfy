# MCP: `stats`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **4**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `stats_breakdown` | HTTP (`tasks:read`) e stdio | Rank agent work by space, agent, person or intelligence level with share, runs, tokens and models. |
| `stats_heatmap` | HTTP (`tasks:read`) e stdio | Return the 7x24 weekly activity grid in milliseconds in the chosen IANA time zone. |
| `stats_quotas` | HTTP (`tasks:read`) e stdio | Return the remaining local quota state per AI program, optionally refreshing local signals for owners and administrators. |
| `stats_summary` | HTTP (`tasks:read`) e stdio | Return headline work statistics, token usage with explicit coverage, previous period comparison and daily series. |

## `stats_breakdown`

Rank agent work by space, agent, person or intelligence level with share, runs, tokens and models.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; first active owner when empty |
| `by` | `string` | não | - | - | space (default), agent, person or level |
| `period` | `integer` | não | - | - | period in days: 7, 14 (default), 30 or 90 |
| `spaceId` | `string` | não | - | - | limit to a single space id |
| `tz` | `string` | não | - | - | IANA time zone name; server zone when empty |

## `stats_heatmap`

Return the 7x24 weekly activity grid in milliseconds in the chosen IANA time zone.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; first active owner when empty |
| `period` | `integer` | não | - | - | period in days: 7, 14 (default), 30 or 90 |
| `spaceId` | `string` | não | - | - | limit to a single space id |
| `tz` | `string` | não | - | - | IANA time zone name; server zone when empty |

## `stats_quotas`

Return the remaining local quota state per AI program, optionally refreshing local signals for owners and administrators.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; first active owner when empty |
| `refresh` | `boolean` | não | - | - | re-read local quota files now (owner and admin only) |

## `stats_summary`

Return headline work statistics, token usage with explicit coverage, previous period comparison and daily series.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; first active owner when empty |
| `period` | `integer` | não | - | - | period in days: 7, 14 (default), 30 or 90 |
| `spaceId` | `string` | não | - | - | limit to a single space id |
| `tz` | `string` | não | - | - | IANA time zone name; server zone when empty |

