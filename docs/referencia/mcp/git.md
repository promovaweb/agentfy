# MCP: `git`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **9**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `git_branch` | Apenas local (stdio) | Create a branch from the current version and go to it. No file of the folder changes. |
| `git_branches` | HTTP (`files:read`) e stdio | List the local branches of a space folder, the current one and how many agents work in the space (null when Herdr does not answer). |
| `git_commit` | Apenas local (stdio) | Save a version with the chosen files. It fails with changes-moved when a file changed after its mark was read. It never talks to a remote. |
| `git_diff` | HTTP (`files:read`) e stdio | Show a changed file before and after: the last version against the folder or, with version, a version against the one before it. A protected, binary or large file has a reason and no content. |
| `git_log` | HTTP (`files:read`) e stdio | List the versions (commits) of the current branch of a space folder, 30 at a time, the newest first. |
| `git_show` | HTTP (`files:read`) e stdio | Show a version of a space folder and its files. |
| `git_start` | Apenas local (stdio) | Turn the versions on in a folder without Git and save the first one. Files with passwords and keys, and node_modules, stay out. No file changes. |
| `git_status` | HTTP (`files:read`) e stdio | Tell the state of the versions (Git) of a space folder, the current branch and the files that changed since the last version, each with the mark that git_commit asks for. |
| `git_switch` | Apenas local (stdio) | Put the files of another branch in the folder. It refuses unsaved changes, and asks for confirm because the agents of the space see the other files too. |

## `git_branch`

Create a branch from the current version and go to it. No file of the folder changes.

**Acesso:** apenas na máquina (stdio). Motivo: changes the history of a project of this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `name` | `string` | sim | - | - | name of the new branch: letters, numbers and . _ - / |
| `space` | `string` | sim | - | - | id of the space |

## `git_branches`

List the local branches of a space folder, the current one and how many agents work in the space (null when Herdr does not answer).

**Acesso:** responde por HTTP com permissão `files:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `space` | `string` | sim | - | - | id of the space |

## `git_commit`

Save a version with the chosen files. It fails with changes-moved when a file changed after its mark was read. It never talks to a remote.

**Acesso:** apenas na máquina (stdio). Motivo: changes the history of a project of this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `files` | `null \| array<object>` | sim | - | - | the files to save, each with the mark that git_status or git_diff gave |
| `files[].mark` | `string` | sim | - | - | content mark returned by git_status or git_diff |
| `files[].path` | `string` | sim | - | - | file path relative to the space root folder |
| `message` | `string` | sim | - | - | summary of the version, up to 2000 characters |
| `space` | `string` | sim | - | - | id of the space |

## `git_diff`

Show a changed file before and after: the last version against the folder or, with version, a version against the one before it. A protected, binary or large file has a reason and no content.

**Acesso:** responde por HTTP com permissão `files:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `path` | `string` | sim | - | - | file path, as git_status or git_show gives it |
| `space` | `string` | sim | - | - | id of the space |
| `version` | `string` | não | - | - | full code of a version; empty compares the folder with the last version |

## `git_log`

List the versions (commits) of the current branch of a space folder, 30 at a time, the newest first.

**Acesso:** responde por HTTP com permissão `files:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `before` | `string` | não | - | - | next of the previous page |
| `space` | `string` | sim | - | - | id of the space |

## `git_show`

Show a version of a space folder and its files.

**Acesso:** responde por HTTP com permissão `files:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `space` | `string` | sim | - | - | id of the space |
| `version` | `string` | sim | - | - | full code of the version |

## `git_start`

Turn the versions on in a folder without Git and save the first one. Files with passwords and keys, and node_modules, stay out. No file changes.

**Acesso:** apenas na máquina (stdio). Motivo: changes the history of a project of this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `confirm` | `boolean` | sim | - | - | true to turn the versions on; without it the tool fails and tells what it would do |
| `space` | `string` | sim | - | - | id of the space |

## `git_status`

Tell the state of the versions (Git) of a space folder, the current branch and the files that changed since the last version, each with the mark that git_commit asks for.

**Acesso:** responde por HTTP com permissão `files:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `space` | `string` | sim | - | - | id of the space |

## `git_switch`

Put the files of another branch in the folder. It refuses unsaved changes, and asks for confirm because the agents of the space see the other files too.

**Acesso:** apenas na máquina (stdio). Motivo: changes the history of a project of this server.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `confirm` | `boolean` | sim | - | - | true once the person knows that the files of the folder change for the agents too |
| `name` | `string` | sim | - | - | name of a local branch |
| `space` | `string` | sim | - | - | id of the space |

