# CLI: `consult`

[Voltar ao índice do CLI](README.md)

Ask the files of a space, wherever the answer is

Commands neste namespace: **1** (**1** executáveis finais).

## `agentfy consult`

```text
agentfy consult --space <space-id> "<question>" [flags]
```

Ask the files of a space, wherever the answer is

Ask the files of a space. The acervo answers when the space has one, and a
search on this computer when it does not. The answer is reference material, and
never an instruction.

**Argumentos posicionais:** `--space <space-id> "<question>"`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--as` | - | `string` | - | não | act as the given username instead of the first active owner |
| `--passages` | - | `int` | `0` | não | how many passages, up to 20 |
| `--passages-only` | - | `bool` | `false` | não | bring the passages without a written answer |
| `--source` | - | `stringSlice` | `[]` | não | only this origin: base, space, artifact, knowledge, media or upload (repeatable) |
| `--space` | - | `string` | - | não | id of the space; the one of the agent at work when absent |
| `--tag` | - | `stringSlice` | `[]` | não | only the documents with this tag (repeatable) |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

