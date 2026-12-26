# CLI: `terminals`

[Voltar ao índice do CLI](README.md)

See the terminals open in Herdr and what the agents are doing

Commands neste namespace: **9** (**8** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy terminals` | See the terminals open in Herdr and what the agents are doing |
| `agentfy terminals keys` | Press keys in a terminal, in order |
| `agentfy terminals list` | List the open terminals of the spaces the user may see |
| `agentfy terminals put` | Send a local file to a terminal via Herdr |
| `agentfy terminals read` | Print the screen of a terminal, without colors |
| `agentfy terminals send` | Send a message to the agent of a terminal, and press Enter |
| `agentfy terminals show` | Show one terminal |
| `agentfy terminals stop` | Ask the agent of a terminal to stop, once |
| `agentfy terminals watch` | Follow the terminals until Ctrl+C, one line per change |

## `agentfy terminals`

```text
agentfy terminals [flags]
```

See the terminals open in Herdr and what the agents are doing

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy terminals keys`

```text
agentfy terminals keys <id> <key>... [flags]
```

Press keys in a terminal, in order

Press keys in a terminal, in order. The keys are: enter, esc, tab, shift+tab, up, down, left, right, ctrl+c, ctrl+d, 1, 2, 3, 4, 5, 6, 7, 8, 9, space.

**Argumentos posicionais:** `<id> <key>...`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy terminals list`

```text
agentfy terminals list [flags]
```

List the open terminals of the spaces the user may see

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | only the terminals of the space with this id |
| `--state` | - | `string` | - | não | only the terminals in this state: working, question, idle, done, error or shell |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy terminals put`

```text
agentfy terminals put <id> <file> [flags]
```

Send a local file to a terminal via Herdr

Send a local file to a terminal via Herdr, preserving its name and extension.

By default, the destination path (and any --message) is typed into the terminal.
Pass --no-notify to only transfer the file and print the destination path.

**Argumentos posicionais:** `<id> <file>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--message` | - | `string` | - | não | optional message sent to the terminal with the destination path |
| `--no-notify` | - | `bool` | `false` | não | do not type the destination path into the terminal |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

### Exemplos

```text
agentfy terminals put t7 ./brief.md --message "Read this brief" --json
```

## `agentfy terminals read`

```text
agentfy terminals read <id> [flags]
```

Print the screen of a terminal, without colors

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--lines` | - | `int` | `0` | não | lines above the screen to include, up to 3000 |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy terminals send`

```text
agentfy terminals send <id> [flags]
```

Send a message to the agent of a terminal, and press Enter

Send a message to the agent of a terminal, and press Enter.

The message comes from the standard input. With --text, it stays visible in the
list of processes of this computer while the command runs.

A terminal that waits for an answer takes no message: use keys. When somebody
has a draft in the terminal, the command waits some seconds and gives up.

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--text` | - | `string` | - | não | the message, instead of the standard input; visible in the list of processes |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

### Exemplos

```text
echo "run the tests again" | agentfy terminals send t7
```

## `agentfy terminals show`

```text
agentfy terminals show <id> [flags]
```

Show one terminal

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy terminals stop`

```text
agentfy terminals stop <id> [flags]
```

Ask the agent of a terminal to stop, once

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy terminals watch`

```text
agentfy terminals watch [flags]
```

Follow the terminals until Ctrl+C, one line per change

Follow the terminals until Ctrl+C, one line per change.

With --json, each line is one event with its name in "event". The first ones are
herdr.changed and terminals.snapshot, the whole list.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | only the terminals of the space with this id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

