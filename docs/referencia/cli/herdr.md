# CLI: `herdr`

[Voltar ao índice do CLI](README.md)

Install and start Herdr, which runs the agents

Commands neste namespace: **3** (**2** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy herdr` | Install and start Herdr, which runs the agents |
| `agentfy herdr install` | Install or update Herdr with its official installer |
| `agentfy herdr start` | Start Herdr when it is stopped |

## `agentfy herdr`

```text
agentfy herdr [flags]
```

Install and start Herdr, which runs the agents

Install and start Herdr, which runs the agents.
Run "agentfy doctor" to see its state. Agentfy never stops nor restarts it.

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy herdr install`

```text
agentfy herdr install [flags]
```

Install or update Herdr with its official installer

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--yes` | - | `bool` | `false` | não | do not ask for confirmation |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy herdr start`

```text
agentfy herdr start [flags]
```

Start Herdr when it is stopped

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--yes` | - | `bool` | `false` | não | do not ask for confirmation |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

