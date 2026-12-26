# MCP: `service`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **1**.

## `service_status`

Read-only status of Agentfy as an operating system service (installed, running, enabled, address, data folder, binary path and service file path).

**Acesso:** responde por HTTP com permissão `install:read` (apenas donos e administradores) e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `name` | `string` | não | - | - | Service name (defaults to agentfy) |
| `system` | `boolean` | não | - | - | Check the machine-wide service instead of the user service |

