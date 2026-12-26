# Referência completa do CLI

Esta referência lista todos os grupos, commands e options visíveis do binário `agentfy`, gerados diretamente da árvore de commands. Títulos e rótulos estão em português do Brasil; nomes, tipos e descrições vêm do binário, em inglês, como ele imprime.

Total: **49** namespaces, **500** commands (**419** executáveis finais).

## Uso da raiz

```text
agentfy [command] [flags]
```

### Options da raiz

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--skill` | - | `bool` | `false` | não | print the guide for agents, in Markdown |
| `--version` | - | `bool` | `false` | não | print the name and the version |

### Options globais

Valem para todos os commands do CLI.

| Option | Atalho | Tipo | Padrão | Obrigatória | Descrição |
| --- | --- | --- | --- | --- | --- |
| `--json` | - | `bool` | `false` | não | write the result, or the error, as JSON on stdout |

## Namespaces

| Namespace | Resumo | Commands | Executáveis |
| --- | --- | ---: | ---: |
| [`about`](about.md) | Show the version and, inside a task, the person and the space it works for | 1 | 1 |
| [`acervo`](acervo.md) | Keep files at Google that answer questions, one acervo by space | 37 | 30 |
| [`apps`](apps.md) | List and disconnect the apps that people authorized, such as ChatGPT and Claude | 3 | 2 |
| [`artifacts`](artifacts.md) | Manage the pages that agents make to show the result of a task | 13 | 12 |
| [`assistants`](assistants.md) | Manage proactive assistants and their periodic checks | 40 | 34 |
| [`attachments`](attachments.md) | Manage the files attached to a task | 7 | 6 |
| [`brand`](brand.md) | Show or change the name, the images and the colors of the installation | 8 | 6 |
| [`calendar`](calendar.md) | Inspect and reorganize scheduled tasks, repetitions and past runs | 4 | 3 |
| [`catalog`](catalog.md) | Browse, validate and install agents and artifact kinds from the public catalog | 15 | 12 |
| [`chat`](chat.md) | Create and continue standalone AI conversations | 21 | 18 |
| [`chats`](chats.md) | Read and answer the conversations with the agents | 5 | 4 |
| [`collaborators`](collaborators.md) (`agents`) | Manage the team of agents: who they are, how they work and what they remember | 24 | 21 |
| [`consult`](consult.md) | Ask the files of a space, wherever the answer is | 1 | 1 |
| [`credentials`](credentials.md) | Keep the keys of other services encrypted; no command shows a value | 4 | 3 |
| [`db`](db.md) | Inspect and migrate the local SQLite database | 3 | 2 |
| [`defaults`](defaults.md) | Show or change what the easy mode uses by default | 3 | 2 |
| [`doctor`](doctor.md) | Check the installation | 1 | 1 |
| [`files`](files.md) | Browse, read and edit files inside a space root folder | 8 | 7 |
| [`git`](git.md) | Keep versions of a space folder with Git, without talking to a remote | 10 | 9 |
| [`herdr`](herdr.md) | Install and start Herdr, which runs the agents | 3 | 2 |
| [`kits`](kits.md) | Manage reference kits of space files | 9 | 8 |
| [`knowledge`](knowledge.md) | Keep, find and link items of knowledge | 32 | 26 |
| [`learnings`](learnings.md) | Record and review what the agents learned in each week | 10 | 9 |
| [`library`](library.md) | Manage the knowledge library: bases, files, kits and links | 24 | 19 |
| [`mcp`](mcp.md) | Run the MCP server over standard input and output | 1 | 1 |
| [`mcp-config`](mcp-config.md) | Manage the MCP servers that the AI programs use, for every space or for one | 9 | 8 |
| [`media`](media.md) | Manage the Mídias library: logos, screenshots, images, audio, video and PDFs | 12 | 11 |
| [`notifications`](notifications.md) | See what happened to the tasks of a user, and clear it | 4 | 3 |
| [`profile`](profile.md) | Show or change the preferences of one user | 3 | 2 |
| [`programs`](programs.md) | Manage the AI programs that may work on a task | 7 | 6 |
| [`projects`](projects.md) | Manage projects with shared memory, files, agents, conversations and automations | 26 | 21 |
| [`push`](push.md) | See and test the devices that get the notifications of a user | 3 | 2 |
| [`questions`](questions.md) | See the questions that the agents are waiting on, and answer them | 5 | 4 |
| [`runs`](runs.md) | See each time that an agent worked on a task | 5 | 4 |
| [`serve`](serve.md) | Start the web app and the API | 1 | 1 |
| [`server`](server.md) | Manage the web server | 3 | 1 |
| [`service`](service.md) | Install, inspect, control and remove Agentfy as an OS service | 9 | 8 |
| [`skills`](skills.md) | Manage AI agent skills globally or inside a space | 12 | 11 |
| [`spaces`](spaces.md) | Manage spaces: a name, a root folder and who may use it | 11 | 10 |
| [`stats`](stats.md) | Show agent work statistics, token usage and local program quotas | 5 | 4 |
| [`steps`](steps.md) | Divide a task in steps that agents do one after the other | 11 | 10 |
| [`system-skills`](system-skills.md) | Inspect and synchronize built-in Agentfy system skills | 7 | 6 |
| [`tasks`](tasks.md) (`automations`) | Manage tasks: what to do, in which space, and who answers for it | 47 | 40 |
| [`terminals`](terminals.md) | See the terminals open in Herdr and what the agents are doing | 9 | 8 |
| [`time`](time.md) | Show how long the agents worked and waited, and correct the times of a run | 6 | 5 |
| [`tokens`](tokens.md) | Manage the access keys that programs use in the MCP server over HTTP | 4 | 3 |
| [`update`](update.md) | See, install and undo new versions of Agentfy | 5 | 4 |
| [`users`](users.md) | Manage users, roles, invites and password reset links | 8 | 7 |
| [`version`](version.md) | Print the name and the version | 1 | 1 |

