# CLI: `db`

[Voltar ao índice do CLI](README.md)

Inspect and migrate the local SQLite database

Commands neste namespace: **3** (**2** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy db` | Inspect and migrate the local SQLite database |
| `agentfy db migrate` | Prepare the data folder and apply pending database migrations |
| `agentfy db status` | Show installation and migration status without modifying disk |

## `agentfy db`

```text
agentfy db [flags]
```

Inspect and migrate the local SQLite database

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy db migrate`

```text
agentfy db migrate [flags]
```

Prepare the data folder and apply pending database migrations

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy db status`

```text
agentfy db status [flags]
```

Show installation and migration status without modifying disk

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

