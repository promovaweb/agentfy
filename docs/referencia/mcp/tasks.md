# MCP: `tasks`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **40**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `tasks_adjust` | HTTP (`tasks:write`) e stdio | Send an adjustment from review to the agent of a task, returning it to running in the same conversation when open or a new run otherwise. |
| `tasks_agents_run` | HTTP (`tasks:write`) e stdio | Make one agent of a task that is running work, again or for the first time, while the others go on. Only for people: refused in the terminal of a task. |
| `tasks_agents_set` | HTTP (`tasks:write`) e stdio | Choose the agents that work together on a task or on a step, up to 5. They work at the same time in the same folder. Who is at work goes on: the list counts from the next round. |
| `tasks_agents_skip` | HTTP (`tasks:write`) e stdio | Go on without an agent that failed. What the others did stays. Only for people: refused in the terminal of a task. |
| `tasks_agents_stop` | HTTP (`tasks:write`) e stdio | Ask one agent of a task to stop, while the others go on. When the answer is still-working, force closes the terminal. Only for people: refused in the terminal of a task. |
| `tasks_archive` | HTTP (`tasks:write`) e stdio | Take a task out of the lists. Nothing is erased; tasks_restore brings it back. |
| `tasks_assignees` | HTTP (`tasks:read`) e stdio | List who may answer for a task of a space. |
| `tasks_board` | HTTP (`tasks:read`) e stdio | Return the board: the tasks in six columns by state, each with its total and the most useful task first. To move a task, use the tool of the action, such as tasks_complete, tasks_adjust or tasks_reopen. |
| `tasks_comments_add` | HTTP (`tasks:write`) e stdio | Post a person or agent comment on a task, optionally linked to an agent and run id. |
| `tasks_comments_list` | HTTP (`tasks:read`) e stdio | List team and agent comments on a task in chronological order, along with the unread count. |
| `tasks_complete` | HTTP (`tasks:write`) e stdio | Mark a task as done (person only; an agent inside a task terminal cannot complete a task). An agent that is working on it stops first. |
| `tasks_create` | HTTP (`tasks:write`) e stdio | Create an idle task in a space. It does not run it; tasks_run does. |
| `tasks_duplicate` | HTTP (`tasks:write`) e stdio | Create an idle task with the same content. |
| `tasks_files_diff` | HTTP (`files:read`) e stdio | Return the comparison of one file of a task, in the unified format and as the text before and after. A file with passwords or keys is refused with file-protected. |
| `tasks_files_list` | HTTP (`files:read`) e stdio | List the files that the agents created, modified or deleted in a task. Files with passwords or keys come with protected true and only the name. |
| `tasks_kits_set` | HTTP (`tasks:write`) e stdio | Associate reference kits and loose space files with an active task. |
| `tasks_layout_get` | Apenas local (stdio) | Return how one user arranges the screen of a task. isDefault tells that the user never chose. |
| `tasks_layout_set` | Apenas local (stdio) | Change how one user arranges the screen of a task. Other tasks and other users keep theirs. |
| `tasks_list` | HTTP (`tasks:read`) e stdio | List the tasks the user may see, the last changed first. The body comes cut at 280 characters; use tasks_show for all of it. |
| `tasks_log_read` | HTTP (`tasks:read`) e stdio | Read or export the local append-only log of a task in json, jsonl or markdown format. |
| `tasks_log_resume` | HTTP (`tasks:write`) e stdio | Build resume context from the task log and start a new run from the interrupted step. |
| `tasks_move` | HTTP (`tasks:write`) e stdio | Move a stopped task to idle, review or done, recording the transition in its history. Moving to done is person-only. |
| `tasks_prompt_preview` | HTTP (`tasks:read`) e stdio | Return the deterministic reading instruction block and prompt preview for a task. |
| `tasks_reopen` | HTTP (`tasks:write`) e stdio | Put a done or review task back to idle. |
| `tasks_restore` | HTTP (`tasks:write`) e stdio | Put an archived task back in the lists. |
| `tasks_run` | HTTP (`tasks:write`) e stdio | Open the agent of a task in a new terminal of its space and hand over the request. It returns once the agent has the request, asks something or fails to open, and does not wait for the end: follow it with runs_show. |
| `tasks_schedule_list` | HTTP (`schedule:write`) e stdio | List the scheduled tasks that the user may see, the next to run first and the paused ones last. |
| `tasks_schedule_pause` | HTTP (`schedule:write`) e stdio | Turn a repetition off and keep its rule. |
| `tasks_schedule_preview` | HTTP (`schedule:write`) e stdio | Tell when a rule would run, without saving anything. |
| `tasks_schedule_remove` | HTTP (`schedule:write`) e stdio | Take a task off the agenda. The task and its history stay. |
| `tasks_schedule_resume` | HTTP (`schedule:write`) e stdio | Turn a repetition on again, from the next moment of its rule. |
| `tasks_schedule_run_now` | HTTP (`schedule:write`) e stdio | Run a scheduled task before its hour. A single run leaves the agenda; a repetition goes on as it was. It returns once the agent has the request and does not wait for the end: follow it with runs_show. |
| `tasks_schedule_set` | HTTP (`schedule:write`) e stdio | Make a task run by itself, once or again and again, or change when it runs. It runs while the server is open. The mode, the time zone, the duration and the skipped dates stay as they were when missing. |
| `tasks_schedule_show` | HTTP (`schedule:write`) e stdio | Return when a task runs, with the next five moments, and what happened the last times. The schedule is null when the task has none. |
| `tasks_show` | HTTP (`tasks:read`) e stdio | Return one task by id, with the whole request. |
| `tasks_similar` | HTTP (`tasks:read`) e stdio | Find up to 3 tasks of a space with the same title or request, or a very close one, archived ones included. Use it before tasks_create, to choose between reusing what was done and starting from zero with fresh. |
| `tasks_stop` | HTTP (`tasks:write`) e stdio | Ask the agent of a task to stop. Its terminal stays open. When the answer is still-working, force closes the terminal. |
| `tasks_tags` | HTTP (`tasks:read`) e stdio | List the tags in use and how many tasks have each one. |
| `tasks_update` | HTTP (`tasks:write`) e stdio | Change only the fields that you send. With revision, a task that changed meanwhile is refused with task-changed. |
| `tasks_usage` | HTTP (`tasks:read`) e stdio | Return the tokens and the time of a task, in all and by agent. workedMs adds up the agents, and clockMs is the time of the clock. unreported counts the conversations whose program told no number. |

## `tasks_adjust`

Send an adjustment from review to the agent of a task, returning it to running in the same conversation when open or a new run otherwise.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agents` | `null \| array<string>` | não | - | - | with several agents, the ids or handles of who gets it; everybody when empty |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |
| `text` | `string` | sim | - | - | what needs to be adjusted |

## `tasks_agents_run`

Make one agent of a task that is running work, again or for the first time, while the others go on. Only for people: refused in the terminal of a task.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agent` | `string` | sim | - | - | id or handle of the agent |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |
| `step` | `string` | não | - | - | id of a step, or its number from 1; the whole task when empty |

## `tasks_agents_set`

Choose the agents that work together on a task or on a step, up to 5. They work at the same time in the same folder. Who is at work goes on: the list counts from the next round.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agents` | `null \| array<object>` | sim | - | - | up to 5 agents by id or handle, each one with its part in the work; an empty list gives a step back to the agents of the task |
| `agents[].collaborator` | `string` | sim | - | - | id or handle of the collaborator |
| `agents[].part` | `string` | não | - | - | what part of the work this collaborator is responsible for |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |
| `revision` | `null \| integer` | não | - | - | revision that you read; the change is refused when the task has another one |
| `step` | `string` | não | - | - | id of a step, or its number from 1; the whole task when empty |

## `tasks_agents_skip`

Go on without an agent that failed. What the others did stays. Only for people: refused in the terminal of a task.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agent` | `string` | sim | - | - | id or handle of the agent |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |
| `step` | `string` | não | - | - | id of a step, or its number from 1; the whole task when empty |

## `tasks_agents_stop`

Ask one agent of a task to stop, while the others go on. When the answer is still-working, force closes the terminal. Only for people: refused in the terminal of a task.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agent` | `string` | sim | - | - | id or handle of the agent |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `force` | `boolean` | não | - | - | close the terminal of an agent that answered still-working |
| `id` | `string` | sim | - | - | id of the task |
| `step` | `string` | não | - | - | id of a step, or its number from 1; the whole task when empty |

## `tasks_archive`

Take a task out of the lists. Nothing is erased; tasks_restore brings it back.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |

## `tasks_assignees`

List who may answer for a task of a space.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `spaceId` | `string` | sim | - | - | id of the space |

## `tasks_board`

Return the board: the tasks in six columns by state, each with its total and the most useful task first. To move a task, use the tool of the action, such as tasks_complete, tasks_adjust or tasks_reopen.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `column` | `string` | não | - | - | only this column: idle, scheduled, running, question, review or done |
| `cursor` | `string` | não | - | - | nextCursor of the column, to bring more of it; goes with column |
| `space` | `string` | não | - | - | only the tasks of this space; every space of the user when empty |
| `tab` | `string` | não | - | - | all, mine, need (questions and tasks waiting for review) or today; all when empty |

## `tasks_comments_add`

Post a person or agent comment on a task, optionally linked to an agent and run id.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agent` | `string` | não | - | - | agent identifier when posting as an agent |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `body` | `string` | sim | - | - | comment text (up to 8000 characters) |
| `runId` | `string` | não | - | - | optional run id linked to this comment |
| `taskId` | `string` | sim | - | - | id of the task |

## `tasks_comments_list`

List team and agent comments on a task in chronological order, along with the unread count.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `after` | `string` | não | - | - | return only comments after this comment id |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `limit` | `integer` | não | - | - | maximum number of comments (1..200; 100 when empty) |
| `taskId` | `string` | sim | - | - | id of the task |

## `tasks_complete`

Mark a task as done (person only; an agent inside a task terminal cannot complete a task). An agent that is working on it stops first.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |

## `tasks_create`

Create an idle task in a space. It does not run it; tasks_run does.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agents` | `null \| array<object>` | não | - | - | up to 5 agents from collaborators_list that work together, each one with its part; goes without collaborator and program |
| `agents[].collaborator` | `string` | sim | - | - | id or handle of the collaborator |
| `agents[].part` | `string` | não | - | - | what part of the work this collaborator is responsible for |
| `artifact` | `string` | não | - | - | kind of a page with the result, asked for along with the task: report, panel, compare, slides, checklist, tool, gallery, email, social, document, print, cards, table, timeline or page |
| `artifactText` | `string` | não | - | - | what the page of artifact shows, up to 2000 characters; the result of the task when empty |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `assigneeId` | `null \| integer` | não | - | - | who answers for the task; the user of this call when empty |
| `body` | `string` | não | - | - | what has to be done, up to 20000 characters; empty with steps |
| `collaborator` | `null \| string` | não | - | - | id or handle from collaborators_list, who does the task; goes without program, intelligence, effort and model |
| `effort` | `null \| string` | não | - | - | quick, normal or high |
| `fresh` | `null \| boolean` | não | - | - | tell the agent to start from zero, without looking at what other tasks did; the space decides when empty |
| `intelligence` | `null \| string` | não | - | - | fast, balanced or capable |
| `model` | `null \| string` | não | - | - | one of the models of a registered program, its first one when empty; the ready programs ignore it |
| `ownFolder` | `null \| boolean` | não | - | - | obsolete and ignored: every task has its own folder |
| `program` | `null \| string` | não | - | - | AI program from programs_list; the system chooses when empty |
| `spaceId` | `string` | sim | - | - | id of the space where the work happens |
| `steps` | `null \| array<object>` | não | - | - | up to 20 steps that agents do one after the other, in place of body |
| `steps[].agent` | `null \| object` | não | - | - | agent override for this step; uses the task agent when omitted |
| `steps[].agent.auto` | `null \| boolean` | não | - | - | when true, let the system choose the AI program automatically |
| `steps[].agent.collaborator` | `null \| string` | não | - | - | id or handle of a collaborator from collaborators_list |
| `steps[].agent.effort` | `null \| string` | não | - | - | effort level: quick, normal or high |
| `steps[].agent.inherited` | `boolean` | não | - | - | when true, inherit the agent configuration from the task |
| `steps[].agent.intelligence` | `null \| string` | não | - | - | intelligence level: fast, balanced or capable |
| `steps[].agent.model` | `null \| string` | não | - | - | model name of a registered program; its first model when empty |
| `steps[].agent.program` | `null \| string` | não | - | - | AI program id from programs_list |
| `steps[].body` | `string` | sim | - | - | instructions for this step |
| `steps[].id` | `string` | não | - | - | existing step id when updating; empty for a new step |
| `steps[].review` | `null \| boolean` | não | - | - | when true, pause for human review after this step finishes |
| `steps[].title` | `null \| string` | não | - | - | step title; the first sentence of body when empty |
| `tags` | `null \| array<string>` | não | - | - | up to 10 tags |
| `title` | `string` | não | - | - | title in one line; the first sentence of the body when empty |

## `tasks_duplicate`

Create an idle task with the same content.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |

## `tasks_files_diff`

Return the comparison of one file of a task, in the unified format and as the text before and after. A file with passwords or keys is refused with file-protected.

**Acesso:** responde por HTTP com permissão `files:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `path` | `string` | sim | - | - | path of the file as tasks_files_list gives it |
| `runId` | `string` | não | - | - | what this run changed; the last one when empty |
| `stepId` | `string` | não | - | - | what this step changed |
| `taskId` | `string` | sim | - | - | id of the task |

## `tasks_files_list`

List the files that the agents created, modified or deleted in a task. Files with passwords or keys come with protected true and only the name.

**Acesso:** responde por HTTP com permissão `files:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `runId` | `string` | não | - | - | only what this run changed; all the runs when empty |
| `stepId` | `string` | não | - | - | only what this step changed |
| `taskId` | `string` | sim | - | - | id of the task |

## `tasks_kits_set`

Associate reference kits and loose space files with an active task.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `kitIds` | `null \| array<string>` | não | - | - | kit ids from the task's space |
| `refFiles` | `null \| array<string>` | não | - | - | loose relative file paths inside the task's space |
| `taskId` | `string` | sim | - | - | id of the task |

## `tasks_layout_get`

Return how one user arranges the screen of a task. isDefault tells that the user never chose.

**Acesso:** apenas na máquina (stdio). Motivo: a preference of the person or of the installation.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `taskId` | `string` | sim | - | - | id of the task |

## `tasks_layout_set`

Change how one user arranges the screen of a task. Other tasks and other users keep theirs.

**Acesso:** apenas na máquina (stdio). Motivo: a preference of the person or of the installation.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `layout` | `string` | sim | - | - | stack (team under the conversation), side (team beside it), solo (only the conversation), files, steps or artifacts (beside the conversation) |
| `taskId` | `string` | sim | - | - | id of the task |

## `tasks_list`

List the tasks the user may see, the last changed first. The body comes cut at 280 characters; use tasks_show for all of it.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `archived` | `boolean` | não | - | - | list the archived tasks instead of the others |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `assigneeId` | `integer` | não | - | - | only the tasks of this user |
| `collaborator` | `string` | não | - | - | only the tasks of this collaborator, by id or handle |
| `cursor` | `string` | não | - | - | nextCursor of the previous page |
| `limit` | `integer` | não | - | - | tasks per page, from 1 to 200; 100 when empty |
| `mine` | `boolean` | não | - | - | only the tasks of the user of this call; wins over assigneeId |
| `query` | `string` | não | - | - | part of the title |
| `spaceId` | `string` | não | - | - | only the tasks of this space |
| `status` | `null \| array<string>` | não | - | - | only these states: idle, scheduled, running, question, review, done |
| `tag` | `string` | não | - | - | only the tasks with this tag |

## `tasks_log_read`

Read or export the local append-only log of a task in json, jsonl or markdown format.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `format` | `string` | não | - | - | output format: json, jsonl or markdown (json when empty) |
| `tail` | `integer` | não | - | - | maximum trailing events to return (1..1000) |
| `taskId` | `string` | sim | - | - | id of the task |

## `tasks_log_resume`

Build resume context from the task log and start a new run from the interrupted step.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `taskId` | `string` | sim | - | - | id of the task to resume |

## `tasks_move`

Move a stopped task to idle, review or done, recording the transition in its history. Moving to done is person-only.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |
| `status` | `string` | sim | - | - | target state: idle, review or done |

## `tasks_prompt_preview`

Return the deterministic reading instruction block and prompt preview for a task.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `taskId` | `string` | sim | - | - | id of the task |

## `tasks_reopen`

Put a done or review task back to idle.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |

## `tasks_restore`

Put an archived task back in the lists.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |

## `tasks_run`

Open the agent of a task in a new terminal of its space and hand over the request. It returns once the agent has the request, asks something or fails to open, and does not wait for the end: follow it with runs_show.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |

## `tasks_schedule_list`

List the scheduled tasks that the user may see, the next to run first and the paused ones last.

**Acesso:** responde por HTTP com permissão `schedule:write` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `spaceId` | `string` | não | - | - | only the tasks of this space |

## `tasks_schedule_pause`

Turn a repetition off and keep its rule.

**Acesso:** responde por HTTP com permissão `schedule:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |

## `tasks_schedule_preview`

Tell when a rule would run, without saving anything.

**Acesso:** responde por HTTP com permissão `schedule:write` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `at` | `string` | não | - | - | moment of once, in RFC 3339, such as 2026-12-24T08:00:00-03:00 |
| `count` | `integer` | não | - | - | how many runs to return, from 1 to 200; 5 when empty |
| `cron` | `string` | não | - | - | expression of cron: minute, hour, day of the month, month, day of the week |
| `dayOfMonth` | `integer` | não | - | - | day of monthly, from 1 to 28 |
| `durationMin` | `null \| integer` | não | - | - | planned minutes in the calendar, from 15 to 480 |
| `kind` | `string` | sim | - | - | once, daily, weekdays, monthly or cron |
| `lastDay` | `boolean` | não | - | - | in monthly, the last day of each month |
| `mode` | `string` | não | - | - | what each run uses: accumulate (the same task) or new (a copy with the date in the title) |
| `skippedDates` | `null \| array<string>` | não | - | - | days without a run, as YYYY-MM-DD |
| `time` | `string` | não | - | - | HH:MM of daily, weekdays and monthly |
| `timezone` | `string` | não | - | - | IANA name, such as America/Sao_Paulo; the current one, or the one of the server, when empty |
| `weekdays` | `null \| array<integer>` | não | - | - | days of weekdays, from 0, which is Sunday, to 6 |

## `tasks_schedule_remove`

Take a task off the agenda. The task and its history stay.

**Acesso:** responde por HTTP com permissão `schedule:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |

## `tasks_schedule_resume`

Turn a repetition on again, from the next moment of its rule.

**Acesso:** responde por HTTP com permissão `schedule:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |

## `tasks_schedule_run_now`

Run a scheduled task before its hour. A single run leaves the agenda; a repetition goes on as it was. It returns once the agent has the request and does not wait for the end: follow it with runs_show.

**Acesso:** responde por HTTP com permissão `schedule:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |

## `tasks_schedule_set`

Make a task run by itself, once or again and again, or change when it runs. It runs while the server is open. The mode, the time zone, the duration and the skipped dates stay as they were when missing.

**Acesso:** responde por HTTP com permissão `schedule:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `at` | `string` | não | - | - | moment of once, in RFC 3339, such as 2026-12-24T08:00:00-03:00 |
| `cron` | `string` | não | - | - | expression of cron: minute, hour, day of the month, month, day of the week |
| `dayOfMonth` | `integer` | não | - | - | day of monthly, from 1 to 28 |
| `durationMin` | `null \| integer` | não | - | - | planned minutes in the calendar, from 15 to 480 |
| `id` | `string` | sim | - | - | id of the task |
| `kind` | `string` | sim | - | - | once, daily, weekdays, monthly or cron |
| `lastDay` | `boolean` | não | - | - | in monthly, the last day of each month |
| `mode` | `string` | não | - | - | what each run uses: accumulate (the same task) or new (a copy with the date in the title) |
| `skippedDates` | `null \| array<string>` | não | - | - | days without a run, as YYYY-MM-DD |
| `time` | `string` | não | - | - | HH:MM of daily, weekdays and monthly |
| `timezone` | `string` | não | - | - | IANA name, such as America/Sao_Paulo; the current one, or the one of the server, when empty |
| `weekdays` | `null \| array<integer>` | não | - | - | days of weekdays, from 0, which is Sunday, to 6 |

## `tasks_schedule_show`

Return when a task runs, with the next five moments, and what happened the last times. The schedule is null when the task has none.

**Acesso:** responde por HTTP com permissão `schedule:write` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |

## `tasks_show`

Return one task by id, with the whole request.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |

## `tasks_similar`

Find up to 3 tasks of a space with the same title or request, or a very close one, archived ones included. Use it before tasks_create, to choose between reusing what was done and starting from zero with fresh.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `body` | `string` | não | - | - | request of the new task |
| `spaceId` | `string` | sim | - | - | id of the space where to look |
| `title` | `string` | não | - | - | title of the new task |

## `tasks_stop`

Ask the agent of a task to stop. Its terminal stays open. When the answer is still-working, force closes the terminal.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `force` | `boolean` | não | - | - | close the terminal of an agent that answered still-working |
| `id` | `string` | sim | - | - | id of the task |

## `tasks_tags`

List the tags in use and how many tasks have each one.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `spaceId` | `string` | não | - | - | only the tags of this space |

## `tasks_update`

Change only the fields that you send. With revision, a task that changed meanwhile is refused with task-changed.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `assigneeId` | `null \| integer` | não | - | - | who answers for the task |
| `autoAgent` | `boolean` | não | - | - | leave the choice of the program to the system again; goes without program, intelligence and effort |
| `body` | `null \| string` | não | - | - | what has to be done |
| `collaborator` | `null \| string` | não | - | - | id or handle from collaborators_list, who does the task; an empty text leaves the collaborator |
| `effort` | `null \| string` | não | - | - | quick, normal or high |
| `fresh` | `null \| boolean` | não | - | - | tell the agent to start from zero, without looking at what other tasks did; counts from the next run on |
| `id` | `string` | sim | - | - | id of the task |
| `intelligence` | `null \| string` | não | - | - | fast, balanced or capable |
| `model` | `null \| string` | não | - | - | one of the models of a registered program, its first one when empty; the ready programs ignore it |
| `program` | `null \| string` | não | - | - | AI program from programs_list |
| `revision` | `null \| integer` | não | - | - | revision that you read; the change is refused when the task has another one |
| `tags` | `null \| array<string>` | não | - | - | all the tags; an empty list removes them |
| `title` | `null \| string` | não | - | - | title in one line |

## `tasks_usage`

Return the tokens and the time of a task, in all and by agent. workedMs adds up the agents, and clockMs is the time of the clock. unreported counts the conversations whose program told no number.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `id` | `string` | sim | - | - | id of the task |

