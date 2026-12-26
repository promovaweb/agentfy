# MCP: `defaults`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **2**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `defaults_set` | Apenas local (stdio) | Change the intelligence (fast, balanced, or capable), the effort (quick, normal, or high), or both, for everyone. Needs an owner or admin. |
| `defaults_show` | Apenas local (stdio) | Return the intelligence and the effort that the easy mode uses for everyone. |

## `defaults_set`

Change the intelligence (fast, balanced, or capable), the effort (quick, normal, or high), or both, for everyone. Needs an owner or admin.

**Acesso:** apenas na máquina (stdio). Motivo: a preference of the person or of the installation.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `effort` | `null \| string` | não | - | - | default effort level for easy mode: quick, normal or high |
| `intelligence` | `null \| string` | não | - | - | default intelligence level for easy mode: fast, balanced or capable |

## `defaults_show`

Return the intelligence and the effort that the easy mode uses for everyone.

**Acesso:** apenas na máquina (stdio). Motivo: a preference of the person or of the installation.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |

