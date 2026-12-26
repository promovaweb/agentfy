# CLI: `questions`

[Voltar ao índice do CLI](README.md)

See the questions that the agents are waiting on, and answer them

Commands neste namespace: **5** (**4** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy questions` | See the questions that the agents are waiting on, and answer them |
| `agentfy questions answer` | Answer an open question, once |
| `agentfy questions dismiss` | Close an open question without answering it |
| `agentfy questions list` | List the open questions of the spaces the user may see, the oldest first |
| `agentfy questions show` | Show an open question and its options |

## `agentfy questions`

```text
agentfy questions [flags]
```

See the questions that the agents are waiting on, and answer them

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy questions answer`

```text
agentfy questions answer <id> [--option <n>...] [--text <text> | --text-stdin] [flags]
```

Answer an open question, once

Answer an open question, once.

Give one option or one text. A question that takes several options has --option
more than once, and may have a text too.

The screen is read again before anything is typed. When it has another question,
or somebody already answered, nothing is sent.

With --text, the answer stays visible in the list of processes of this computer
while the command runs: --text-stdin avoids that.

**Argumentos posicionais:** `<id> [--option <n>...] [--text <text> | --text-stdin]`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--option` | - | `intSlice` | `[]` | não | number of the option, as in show; again, or with commas, for several |
| `--text` | - | `string` | - | não | the answer, when the question takes a text; visible in the list of processes |
| `--text-stdin` | - | `bool` | `false` | não | read the answer from the standard input |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy questions dismiss`

```text
agentfy questions dismiss <id> [flags]
```

Close an open question without answering it

Close an open question without answering it.

The agent gets no answer. When the question is written in the conversation,
nothing is sent. In the box of a program, Escape is pressed, as a person would do
in the terminal. The Antigravity then goes on without the answer; the other
programs stop. The result tells which one happened.

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy questions list`

```text
agentfy questions list [flags]
```

List the open questions of the spaces the user may see, the oldest first

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--space` | - | `string` | - | não | only the questions of the space with this id |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy questions show`

```text
agentfy questions show <id> [flags]
```

Show an open question and its options

**Argumentos posicionais:** `<id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

