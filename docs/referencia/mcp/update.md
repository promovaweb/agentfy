# MCP: `update`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **1**.

## `update_status`

Read the installed version, the newest one that is known, the update in progress and the history. It asks nothing to the internet and changes nothing. Updating is for a person, on the web or with "agentfy update apply".

**Acesso:** responde por HTTP com permissão `install:read` (apenas donos e administradores) e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first owner when empty |

