---
name: agentfy-questions
min_agentfy_version: 0.8.2
description: Orienta como formular perguntas claras quando faltar definição da pessoa e como consultar perguntas abertas no Agentfy.
---

# Perguntas para a pessoa no Agentfy

Use esta skill sempre que um pedido tiver ambiguidade relevante que mude o resultado esperado e exija escolha da pessoa.

## Como formular boas perguntas

1. Pergunte apenas quando a resposta mudar a entrega. Evite perguntas triviais que podem ser resolvidas lendo os arquivos do espaço.
2. Apresente opções curtas, objetivas e com uma recomendação clara quando houver preferência técnica.
3. Escreva em linguagem simples, sem jargão desnecessário, explicando o impacto prático de cada escolha.
4. Aguarde a resposta da pessoa antes de seguir com mudanças irreversíveis.

## Comandos e tools disponíveis hoje

Para consultar perguntas abertas e acompanhar a conversa:

- CLI: `agentfy questions list --space <space-id> --json`
- CLI: `agentfy questions show <question-id> --json`
- CLI: `agentfy automations comments add <task-id> --text "<pergunta objetiva>" --json`
- MCP: `questions_list`, `questions_show`, `tasks_comments_add`

Nunca responda uma pergunta aberta em nome da pessoa sem instrução explícita.
