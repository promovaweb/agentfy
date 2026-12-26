# CLI: `chats`

[Voltar ao índice do CLI](README.md)

Read and answer the conversations with the agents

Commands neste namespace: **5** (**4** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy chats` | Read and answer the conversations with the agents |
| `agentfy chats interrupt` | Ask the agent of a conversation to stop what it is doing, once |
| `agentfy chats list` | List the conversations of the spaces the user may see, the last active first |
| `agentfy chats send` | Send a message to the agent of a conversation |
| `agentfy chats show` | Print a conversation, also after its terminal closed |

## `agentfy chats`

```text
agentfy chats [flags]
```

Read and answer the conversations with the agents

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chats interrupt`

```text
agentfy chats interrupt <id> [flags]
```

Ask the agent of a conversation to stop what it is doing, once

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chats list`

```text
agentfy chats list [flags]
```

List the conversations of the spaces the user may see, the last active first

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | only the conversations of the space with this id |
| `--state` | - | `string` | - | não | only the conversations in this state: working, question, idle or done |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy chats send`

```text
agentfy chats send <id> [flags]
```

Send a message to the agent of a conversation

Send a message to the agent of a conversation.

Without --text, the message comes from the standard input. With --text, it stays
visible in the list of processes of this computer while the command runs.

The agent receives the path of each file of --file, and reads it from where it is.

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--file` | - | `stringArray` | `[]` | não | a file of this computer to go with the message; repeat for more |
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
echo "run the tests again" | agentfy chats send <id>
  agentfy chats send <id> --text "check the prices" --file menu.png
```

## `agentfy chats show`

```text
agentfy chats show <id> [flags]
```

Print a conversation, also after its terminal closed

**Argumentos posicionais:** `<id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--detail` | - | `string` | `all` | não | how much to show: all, important or messages |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

