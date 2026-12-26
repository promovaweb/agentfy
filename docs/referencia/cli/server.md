# CLI: `server`

[Voltar ao índice do CLI](README.md)

Manage the web server

Commands neste namespace: **3** (**1** executáveis finais).

## Lista de commands

| Command | Resumo |
| --- | --- |
| `agentfy server` | Manage the web server |
| `agentfy server user` | Manage who can sign in |
| `agentfy server user set` | Create a user or replace the password |

## `agentfy server`

```text
agentfy server [flags]
```

Manage the web server

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy server user`

```text
agentfy server user [flags]
```

Manage who can sign in

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## `agentfy server user set`

```text
agentfy server user set <username> --stdin [flags]
```

Create a user or replace the password

Create a user or replace the password of an existing one.
The password is the first line of standard input.

**Argumentos posicionais:** `<username> --stdin`

### Options

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--stdin` | - | `bool` | `false` | não | read the password from standard input (required) |

### Options globais

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

