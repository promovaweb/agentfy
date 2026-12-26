# CLI: `push`

[Voltar ao índice do CLI](README.md)

See and test the devices that get the notifications of a user

Commands neste namespace: **3** (**2** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy push` | See and test the devices that get the notifications of a user |
| `agentfy push status` | Show the devices of the user and the public key of this server |
| `agentfy push test` | Send a test to every device of the user, whatever the events chosen |

## `agentfy push`

```text
agentfy push [flags]
```

See and test the devices that get the notifications of a user

See and test the devices that get the notifications of a user.

A device is added in the web app, in the bell, since only a browser can accept notifications.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy push status`

```text
agentfy push status [flags]
```

Show the devices of the user and the public key of this server

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy push test`

```text
agentfy push test [flags]
```

Send a test to every device of the user, whatever the events chosen

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

