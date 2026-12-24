---
name: agentfy-collaborators
min_agentfy_version: 0.8.2
description: Orienta a criar ou ajustar fichas dos agentes da equipe no Agentfy conversando com a pessoa, conferindo com dry-run antes de gravar. Use quando a tarefa pedir para montar ou ajustar um agente, exportar ou importar ficha, ou consultar o formato da ficha.
---

# Configurar agentes da equipe no Agentfy

Esta habilidade orienta a montar ou ajustar a ficha de um agente da equipe por
meio de uma conversa curta com a pessoa, sempre validando o arquivo antes de gravar.

Aqui, "agente" é um membro da equipe com ficha própria. O Claude Code, o Codex e os
outros são programas de IA. Nos comandos, nas tools e no formato do arquivo, o
agente aparece como `collaborator`.

## Como conduzir a entrevista

1. Faça perguntas curtas, **uma por vez**, em português simples do dia a dia,
   sem jargão técnico.
2. Cubra os pontos essenciais nesta ordem:
   - **Função**: o que esse agente faz na prática e em qual área atua.
   - **Tom e estilo**: como ele fala (formal, neutro ou descontraído), tamanho
     das respostas e formato preferido de entrega.
   - **O que sempre faz**: hábitos obrigatórios em toda entrega.
   - **O que nunca faz**: limites claros que ele precisa respeitar.
   - **Alçada**: o que pode decidir sozinho, o que pergunta antes e o que não
     pode fazer.
3. A alçada pedida na conversa nunca passa do que a pessoa que abriu a tarefa
   pode conceder. Só quem gerencia a equipe (dono ou administrador) pode criar
   ou alterar agentes.

## Conferir o formato da ficha

Para ver todos os campos aceitos, limites e listas fechadas do formato
`agentfy.collaborator/1`:

```bash
agentfy collaborators schema --json
```

No MCP, use a tool `collaborators_schema`.

## Validar antes de gravar

Monte o JSON completo no formato `agentfy.collaborator/1` e confira primeiro
sem gravar nada:

- Ficha nova:

```bash
agentfy collaborators import --stdin --dry-run --json <<'EOF'
{ ... }
EOF
```

- Ajustar agente existente (preserva handle, espaços e pessoas):

```bash
agentfy collaborators import --stdin --dry-run --into <id-do-agente> --json <<'EOF'
{ ... }
EOF
```

Se houver campos inválidos, o comando devolve todos os problemas de uma vez,
com o caminho do campo e o que é aceito. Corrija e rode a conferência de novo.

## Pedir o aceite e gravar

1. Mostre para a pessoa um resumo curto e claro da ficha (e o que vai mudar,
   quando for um ajuste).
2. Peça o aceite explícito antes de salvar.
3. Só depois do aceite, grave sem `--dry-run`:

```bash
agentfy collaborators import --stdin --json <<'EOF'
{ ... }
EOF
```

Ou, para atualizar um agente existente:

```bash
agentfy collaborators import --stdin --into <id-do-agente> --json <<'EOF'
{ ... }
EOF
```

No MCP, use `collaborators_import` com `dryRun: true` para conferir e
`dryRun: false` após o aceite da pessoa.

Se a permissão for recusada, informe a pessoa com clareza e não tente
contornar a recusa.
