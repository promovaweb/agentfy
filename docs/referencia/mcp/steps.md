# MCP: `steps`

[Voltar ao índice do MCP](README.md)

Tools neste namespace: **10**.

## Lista de tools

| Tool | Acesso | Resumo |
| --- | --- | --- |
| `steps_adjust` | HTTP (`tasks:write`) e stdio | Give a step that waits for a person back to its agent, saying what to change. Only for people: refused in the terminal of a task. |
| `steps_approve` | HTTP (`tasks:write`) e stdio | Accept a step that waits for a person, and go on. Only for people: refused in the terminal of a task. |
| `steps_check` | HTTP (`tasks:write`) e stdio | For the agent that coordinates a task: accept a step that ended, with a summary, or give it back with what is missing. |
| `steps_continue` | HTTP (`tasks:write`) e stdio | Wake the agent that coordinates a task, after it stopped halfway. Only for people: refused in the terminal of a task. |
| `steps_list` | HTTP (`tasks:read`) e stdio | List the steps of a task with their requests, states and summaries. A task with a single request has none. |
| `steps_rerun` | HTTP (`tasks:write`) e stdio | Do a step again. The ones after it go back to the queue, and a task that is not running starts. Only for people: refused in the terminal of a task. |
| `steps_runs` | HTTP (`tasks:read`) e stdio | List each time that an agent worked on a step, the oldest first, with what it received. |
| `steps_set` | HTTP (`tasks:write`) e stdio | Replace the steps of a task that did not run yet, also while it runs. A step that ran may be left out, and stays in its place. Only for people: refused in the terminal of a task. |
| `steps_skip` | HTTP (`tasks:write`) e stdio | Leave a step out, stopping its agent. Only for people: refused in the terminal of a task. |
| `steps_start` | HTTP (`tasks:write`) e stdio | For the agent that coordinates a task: open the agent of the next step. It returns once that agent has the request. End your turn after it: a message tells you when the step ends. |

## `steps_adjust`

Give a step that waits for a person back to its agent, saying what to change. Only for people: refused in the terminal of a task.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `step` | `string` | sim | - | - | id of the step, or its number from 1 |
| `taskId` | `string` | sim | - | - | id of the task |
| `text` | `string` | sim | - | - | what has to change, up to 4000 characters |

## `steps_approve`

Accept a step that waits for a person, and go on. Only for people: refused in the terminal of a task.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `step` | `string` | sim | - | - | id of the step, or its number from 1 |
| `taskId` | `string` | sim | - | - | id of the task |

## `steps_check`

For the agent that coordinates a task: accept a step that ended, with a summary, or give it back with what is missing.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `agents` | `null \| array<string>` | não | - | - | when not ok and with several agents, the ids or handles of who does it again; everybody when empty |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `feedback` | `string` | não | - | - | when not ok, what is missing, up to 4000 characters; it goes to the agent of the step |
| `ok` | `boolean` | sim | - | - | whether the step does what was asked |
| `runId` | `string` | sim | - | - | id of the run that you coordinate |
| `step` | `string` | sim | - | - | id of the step, or its number from 1 |
| `summary` | `string` | não | - | - | when ok, what is ready, up to 4000 characters |
| `taskId` | `string` | sim | - | - | id of the task |

## `steps_continue`

Wake the agent that coordinates a task, after it stopped halfway. Only for people: refused in the terminal of a task.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `taskId` | `string` | sim | - | - | id of the task |

## `steps_list`

List the steps of a task with their requests, states and summaries. A task with a single request has none.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `taskId` | `string` | sim | - | - | id of the task |

## `steps_rerun`

Do a step again. The ones after it go back to the queue, and a task that is not running starts. Only for people: refused in the terminal of a task.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `step` | `string` | sim | - | - | id of the step, or its number from 1 |
| `taskId` | `string` | sim | - | - | id of the task |

## `steps_runs`

List each time that an agent worked on a step, the oldest first, with what it received.

**Acesso:** responde por HTTP com permissão `tasks:read` e por stdio na máquina.

**Efeito:** somente leitura.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `step` | `string` | sim | - | - | id of the step, or its number from 1 |
| `taskId` | `string` | sim | - | - | id of the task |

## `steps_set`

Replace the steps of a task that did not run yet, also while it runs. A step that ran may be left out, and stays in its place. Only for people: refused in the terminal of a task.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `revision` | `null \| integer` | não | - | - | revision that you read; the change is refused when the task has another one |
| `steps` | `null \| array<object>` | sim | - | - | the steps in order, up to 20; a step that exists keeps its id, and one alone makes a plain task again |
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
| `taskId` | `string` | sim | - | - | id of the task |

## `steps_skip`

Leave a step out, stopping its agent. Only for people: refused in the terminal of a task.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `step` | `string` | sim | - | - | id of the step, or its number from 1 |
| `taskId` | `string` | sim | - | - | id of the task |

## `steps_start`

For the agent that coordinates a task: open the agent of the next step. It returns once that agent has the request. End your turn after it: a message tells you when the step ends.

**Acesso:** responde por HTTP com permissão `tasks:write` e por stdio na máquina.

**Efeito:** altera dados ou estado.

### Parâmetros

| Parâmetro | Tipo | Obrigatório | Valores aceitos | Padrão | Descrição |
| --- | --- | --- | --- | --- | --- |
| `as` | `string` | não | - | - | username to act as; the first active owner when empty |
| `runId` | `string` | sim | - | - | id of the run that you coordinate |
| `taskId` | `string` | sim | - | - | id of the task |

