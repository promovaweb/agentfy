# Referência completa do MCP

Esta referência lista todos os prefixos, tools e parâmetros registrados no servidor MCP do `agentfy`, gerados diretamente do registro de tools e da política HTTP. Títulos e rótulos estão em português do Brasil; nomes, tipos e descrições vêm do binário, em inglês, como ele anuncia.

Total: **46** namespaces, **382** tools.

## Namespaces

| Namespace | Resumo | Tools |
| --- | --- | ---: |
| [`about`](about.md) | Show the version and, inside a task, the person and the space it works for | 1 |
| [`acervo`](acervo.md) | Keep files at Google that answer questions, one acervo by space | 28 |
| [`agents`](agents.md) | Return how many agents may work at the same time in this server, how many work and wait now, and the memory and the disk in bytes. | 2 |
| [`apps`](apps.md) | List and disconnect the apps that people authorized, such as ChatGPT and Claude | 2 |
| [`artifacts`](artifacts.md) | Manage the pages that agents make to show the result of a task | 11 |
| [`assistants`](assistants.md) | Manage proactive assistants and their periodic checks | 34 |
| [`attachments`](attachments.md) | Manage the files attached to a task | 5 |
| [`brand`](brand.md) | Show or change the name, the images and the colors of the installation | 5 |
| [`calendar`](calendar.md) | Inspect and reorganize scheduled tasks, repetitions and past runs | 3 |
| [`catalog`](catalog.md) | Browse, validate and install agents and artifact kinds from the public catalog | 11 |
| [`chat`](chat.md) | Create and continue standalone AI conversations | 17 |
| [`chats`](chats.md) | Read and answer the conversations with the agents | 4 |
| [`collaborators`](collaborators.md) | Manage the team of agents: who they are, how they work and what they remember | 19 |
| [`consult`](consult.md) | Ask the files of a space, wherever the answer is | 1 |
| [`credentials`](credentials.md) | Keep the keys of other services encrypted; no command shows a value | 1 |
| [`db`](db.md) | Inspect and migrate the local SQLite database | 1 |
| [`defaults`](defaults.md) | Show or change what the easy mode uses by default | 2 |
| [`doctor`](doctor.md) | Check the installation | 1 |
| [`files`](files.md) | Browse, read and edit files inside a space root folder | 7 |
| [`git`](git.md) | Keep versions of a space folder with Git, without talking to a remote | 9 |
| [`kits`](kits.md) | Manage reference kits of space files | 5 |
| [`knowledge`](knowledge.md) | Keep, find and link items of knowledge | 24 |
| [`learnings`](learnings.md) | Record and review what the agents learned in each week | 7 |
| [`library`](library.md) | Manage the knowledge library: bases, files, kits and links | 20 |
| [`mcp`](mcp.md) | Run the MCP server over standard input and output | 7 |
| [`media`](media.md) | Manage the Mídias library: logos, screenshots, images, audio, video and PDFs | 12 |
| [`notifications`](notifications.md) | See what happened to the tasks of a user, and clear it | 3 |
| [`palette`](palette.md) | Calculate a palette in both themes and save nothing. Says which color was adjusted to be easy to read, and the contrast of each pair. | 1 |
| [`palettes`](palettes.md) | List the ready palettes, with their colors in the light and in the dark theme. | 1 |
| [`profile`](profile.md) | Show or change the preferences of one user | 4 |
| [`programs`](programs.md) | Manage the AI programs that may work on a task | 6 |
| [`projects`](projects.md) | Manage projects with shared memory, files, agents, conversations and automations | 21 |
| [`questions`](questions.md) | See the questions that the agents are waiting on, and answer them | 4 |
| [`runs`](runs.md) | See each time that an agent worked on a task | 4 |
| [`service`](service.md) | Install, inspect, control and remove Agentfy as an OS service | 1 |
| [`skills`](skills.md) | Manage AI agent skills globally or inside a space | 13 |
| [`spaces`](spaces.md) | Manage spaces: a name, a root folder and who may use it | 8 |
| [`stats`](stats.md) | Show agent work statistics, token usage and local program quotas | 4 |
| [`steps`](steps.md) | Divide a task in steps that agents do one after the other | 10 |
| [`system`](system.md) | List built-in Agentfy system skills and their sync status for a space or the global scope. | 5 |
| [`tasks`](tasks.md) | Manage tasks: what to do, in which space, and who answers for it | 40 |
| [`terminals`](terminals.md) | See the terminals open in Herdr and what the agents are doing | 7 |
| [`time`](time.md) | Show how long the agents worked and waited, and correct the times of a run | 5 |
| [`tokens`](tokens.md) | Manage the access keys that programs use in the MCP server over HTTP | 2 |
| [`update`](update.md) | See, install and undo new versions of Agentfy | 1 |
| [`users`](users.md) | Manage users, roles, invites and password reset links | 3 |

