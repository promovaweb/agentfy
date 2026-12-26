# CLI: `learnings`

[Voltar ao índice do CLI](README.md)

Record and review what the agents learned in each week

Commands neste namespace: **10** (**9** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy learnings` | Record and review what the agents learned in each week |
| `agentfy learnings add` | Record something new in the week of today |
| `agentfy learnings brief` | Show what the next work receives |
| `agentfy learnings consolidate` | Take reviewed learnings to conhecimento or to a base of the library |
| `agentfy learnings discard` | Discard a learning and keep it in the file |
| `agentfy learnings draft` | Suggest the text to consolidate learnings |
| `agentfy learnings review` | Mark a learning as reviewed, so that it goes to the next works |
| `agentfy learnings show` | Show a week such as 2026-S52; the current one when absent |
| `agentfy learnings update` | Correct the text or change the state of a learning |
| `agentfy learnings weeks` | List the weeks |

## `agentfy learnings`

```text
agentfy learnings [flags]
```

Record and review what the agents learned in each week

Record and review what the agents learned in each week of a space.
Each week is a Markdown file in the folder aprendizados of the space.
An agent only records. A person reviews, corrects, discards and consolidates,
and only what was reviewed goes to the next works.

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--space` | - | `string` | - | não | space id; in the terminal of a work, its own space when absent |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy learnings add`

```text
agentfy learnings add --text <text> [flags]
```

Record something new in the week of today

**Argumentos posicionais:** `--text <text>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--chat` | - | `string` | - | não | id of the conversation it came from |
| `--reviewed` | - | `bool` | `false` | não | record it as already reviewed; only for a person |
| `--task` | - | `string` | - | não | id of the task it came from |
| `--text` | - | `string` | - | sim | what was learned, in one sentence of up to 500 characters, without secrets |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--space` | - | `string` | - | não | space id; in the terminal of a work, its own space when absent |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy learnings brief`

```text
agentfy learnings brief [flags]
```

Show what the next work receives

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--space` | - | `string` | - | não | space id; in the terminal of a work, its own space when absent |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy learnings consolidate`

```text
agentfy learnings consolidate <learning-id>... [flags]
```

Take reviewed learnings to conhecimento or to a base of the library

**Argumentos posicionais:** `<learning-id>...`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--append` | - | `bool` | `false` | não | add to a file that exists |
| `--base` | - | `string` | - | não | id of a base of the library; the folder conhecimento of the space when absent |
| `--confirm` | - | `bool` | `false` | não | consolidate again what already has a destination |
| `--content-file` | - | `string` | - | não | file with the final text; the suggested one when absent |
| `--path` | - | `string` | - | não | Markdown file inside the destination |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--space` | - | `string` | - | não | space id; in the terminal of a work, its own space when absent |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy learnings discard`

```text
agentfy learnings discard <learning-id> [flags]
```

Discard a learning and keep it in the file

**Argumentos posicionais:** `<learning-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--space` | - | `string` | - | não | space id; in the terminal of a work, its own space when absent |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy learnings draft`

```text
agentfy learnings draft <learning-id>... [flags]
```

Suggest the text to consolidate learnings

**Argumentos posicionais:** `<learning-id>...`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--space` | - | `string` | - | não | space id; in the terminal of a work, its own space when absent |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy learnings review`

```text
agentfy learnings review <learning-id> [flags]
```

Mark a learning as reviewed, so that it goes to the next works

**Argumentos posicionais:** `<learning-id>`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--space` | - | `string` | - | não | space id; in the terminal of a work, its own space when absent |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy learnings show`

```text
agentfy learnings show [week] [flags]
```

Show a week such as 2026-S52; the current one when absent

**Argumentos posicionais:** `[week]`

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--space` | - | `string` | - | não | space id; in the terminal of a work, its own space when absent |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy learnings update`

```text
agentfy learnings update <learning-id> [flags]
```

Correct the text or change the state of a learning

**Argumentos posicionais:** `<learning-id>`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--revision` | - | `string` | - | não | revision that was read; another one is refused |
| `--state` | - | `string` | - | não | new, reviewed or discarded |
| `--text` | - | `string` | - | não | the correct text |

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--space` | - | `string` | - | não | space id; in the terminal of a work, its own space when absent |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy learnings weeks`

```text
agentfy learnings weeks [flags]
```

List the weeks

### Options herdadas do grupo

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--space` | - | `string` | - | não | space id; in the terminal of a work, its own space when absent |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

