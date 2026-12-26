# CLI: `serve`

[Voltar ao índice do CLI](README.md)

Start the web app and the API

Commands neste namespace: **1** (**1** executáveis finais).

## `agentfy serve`

```text
agentfy serve [flags]
```

Start the web app and the API

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--host` | - | `string` | `127.0.0.1` | não | address to listen on |
| `--port` | - | `int` | `4460` | não | port to listen on; 0 picks a free one |
| `--public-url` | - | `string` | - | não | address people open in the browser |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

