# Changelog

As novidades de cada versão do Agentfy, para quem usa. As versões seguem o
[SemVer](https://semver.org/lang/pt-BR/).

## [0.11.0] - 2026-12-24

Os membros da equipe com ficha passam a se chamar **agentes**, no lugar de
"colaboradores", para não confundir com as pessoas que usam o Agentfy.

- **Agentes e programas de IA.** Nas telas e nos guias, "agente" é quem você
  contrata para a equipe. Claude Code, Codex, OpenCode e Antigravity CLI são os
  "programas de IA" que fazem o trabalho.
- **Comando novo.** `agentfy agents` faz o mesmo que `agentfy collaborators`,
  que continua funcionando.
- **Atualização direto daqui.** O Agentfy passa a buscar as versões novas nas
  releases deste repositório, com a mesma conferência de assinatura.

## [0.10.0] - 2026-12-24

No Windows, o Agentfy passa a funcionar pelo WSL, com o arquivo de Linux. Os
arquivos `.exe` deixam de ser publicados.

- **Habilidades sempre em dia.** As habilidades dos agentes passam a vir deste
  repositório e a se atualizar sozinhas. Sem internet, o Agentfy usa a cópia que
  já vem com ele. Em **Configurações › Habilidades** você vê de onde veio cada
  uma e pode desligar a atualização.
- **Instalação pela versão mais nova.** Os comandos do
  [guia de instalação](docs/install.md) baixam sempre a versão atual. Para
  escolher outra, há o guia [Instalar uma versão específica](docs/versao-especifica.md).
- **Guia do Tailscale.** [Abrir pelo Tailscale](docs/tailscale.md) mostra como
  ter um endereço com HTTPS só para os seus aparelhos.

## [0.9.0] - 2026-12-24

Primeira versão publicada neste repositório. Os arquivos de cada sistema e o
`SHA256SUMS` passam a sair aqui, e os problemas e pedidos são recebidos nas
[issues](https://github.com/promovaweb/agentfy-core/issues).

O que o Agentfy já faz nesta versão:

- **Tarefas para agentes de IA pelo navegador**, com Claude Code, Codex,
  OpenCode e Antigravity CLI: conversa, arquivos, o que mudou e o quadro com o
  andamento.
- **Para revisar.** O agente termina e a tarefa espera a sua revisão: você
  conclui, pede ajuste ou move para outro estado.
- **Perguntas do agente** respondidas na tela, em qualquer um dos quatro
  programas.
- **Artefatos.** O agente entrega páginas prontas em quinze formatos, e a janela
  "Criar artefato" escolhe o formato quando você não diz qual quer.
- **Equipe.** Agentes contratados a partir de vagas prontas, com ficha própria, e
  um agente gerente que reparte o trabalho.
- **Agenda, espaços por cliente ou projeto e convites** com papéis de dono,
  administrador e membro.
- **Quanto resta** do limite de cada programa de IA.
- **Atualização pelo próprio aplicativo**, com assinatura conferida, cópia do
  banco antes da troca e volta à versão anterior.
- **Serviço** em Linux, macOS e Windows, CLI completa e servidor MCP.
