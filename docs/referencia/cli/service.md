# CLI: `service`

[Voltar ao índice do CLI](README.md)

Install, inspect, control and remove Agentfy as an OS service

Commands neste namespace: **9** (**8** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy service` | Install, inspect, control and remove Agentfy as an OS service |
| `agentfy service install` | Install or update Agentfy as a background service |
| `agentfy service logs` | Show recent logs of the Agentfy service |
| `agentfy service remove` | Stop and remove the Agentfy service (keeps your data) |
| `agentfy service restart` | Restart the Agentfy service |
| `agentfy service show` | Print the service file that install would write, without writing it |
| `agentfy service start` | Start the installed Agentfy service |
| `agentfy service status` | Show whether Agentfy is installed and running as a service |
| `agentfy service stop` | Stop the running Agentfy service |

## `agentfy service`

```text
agentfy service [flags]
```

Install, inspect, control and remove Agentfy as an OS service

Install, inspect, control and remove Agentfy as an operating system service.

Supports Linux (systemd user unit or --system), macOS (LaunchAgent or --system LaunchDaemon)
and Windows (user scheduled task at logon or --system scheduled task at boot as SYSTEM).

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy service install`

```text
agentfy service install [flags]
```

Install or update Agentfy as a background service

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--copy` | - | `bool` | `false` | não | copy the binary to the recommended system path first |
| `--dry-run` | - | `bool` | `false` | não | show what would be written and run without making changes |
| `--home` | - | `string` | - | não | data folder (AGENTFY_HOME); defaults to the current data folder |
| `--host` | - | `string` | `127.0.0.1` | não | bind host passed to agentfy serve |
| `--name` | - | `string` | `agentfy` | não | service name |
| `--no-start` | - | `bool` | `false` | não | install without starting the service |
| `--port` | - | `int` | `4460` | não | TCP port passed to agentfy serve |
| `--public-url` | - | `string` | - | não | public URL passed to agentfy serve |
| `--system` | - | `bool` | `false` | não | install as a machine-wide service (requires administrator) |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy service logs`

```text
agentfy service logs [flags]
```

Show recent logs of the Agentfy service

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--follow` | - | `bool` | `false` | não | follow new log lines until Ctrl+C |
| `--lines` | - | `int` | `100` | não | number of recent lines to display |
| `--name` | - | `string` | `agentfy` | não | service name |
| `--system` | - | `bool` | `false` | não | target the machine-wide service |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy service remove`

```text
agentfy service remove [flags]
```

Stop and remove the Agentfy service (keeps your data)

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--dry-run` | - | `bool` | `false` | não | show what would be removed without making changes |
| `--name` | - | `string` | `agentfy` | não | service name |
| `--system` | - | `bool` | `false` | não | target the machine-wide service |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy service restart`

```text
agentfy service restart [flags]
```

Restart the Agentfy service

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--name` | - | `string` | `agentfy` | não | service name |
| `--system` | - | `bool` | `false` | não | target the machine-wide service |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy service show`

```text
agentfy service show [flags]
```

Print the service file that install would write, without writing it

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--copy` | - | `bool` | `false` | não | copy the binary to the recommended system path first |
| `--home` | - | `string` | - | não | data folder (AGENTFY_HOME); defaults to the current data folder |
| `--host` | - | `string` | `127.0.0.1` | não | bind host passed to agentfy serve |
| `--name` | - | `string` | `agentfy` | não | service name |
| `--port` | - | `int` | `4460` | não | TCP port passed to agentfy serve |
| `--public-url` | - | `string` | - | não | public URL passed to agentfy serve |
| `--system` | - | `bool` | `false` | não | install as a machine-wide service (requires administrator) |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy service start`

```text
agentfy service start [flags]
```

Start the installed Agentfy service

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--name` | - | `string` | `agentfy` | não | service name |
| `--system` | - | `bool` | `false` | não | target the machine-wide service |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy service status`

```text
agentfy service status [flags]
```

Show whether Agentfy is installed and running as a service

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--name` | - | `string` | `agentfy` | não | service name |
| `--system` | - | `bool` | `false` | não | target the machine-wide service |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy service stop`

```text
agentfy service stop [flags]
```

Stop the running Agentfy service

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--name` | - | `string` | `agentfy` | não | service name |
| `--system` | - | `bool` | `false` | não | target the machine-wide service |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

