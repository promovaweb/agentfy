# Changelog

As novidades de cada versão do Agentfy, para quem usa. As versões seguem o
[SemVer](https://semver.org/lang/pt-BR/).

## [0.20.3] - 2026-12-26

### Melhorias

- Tela de Assistentes refeita: a lista fica ao lado e a área principal mostra
  as Novidades, com o texto inteiro do que cada assistente achou e os links
  clicáveis. Pausar, ligar e parar a um clique. Com um assistente só, ele já
  abre.
- Sem nenhum assistente, a tela explica o que é e traz exemplos prontos.

### Correções

- "Conferindo agora, agora" virou "Conferindo agora".

## [0.20.2] - 2026-12-26

### Correções

- Em Arquivos, entrar numa pasta e abrir Versões levam ao endereço certo.
- O aviso de ação concluída não cobre mais a caixa de escrever.
- Atualizar logo depois de uma versão sair não falha mais com "lista de
  versões não assinada": o Agentfy tenta de novo sozinho.
- O guia dentro do sistema fala em Automações; a tela de agentes se chama
  Agentes em todo lugar.

### Melhorias

- Tela de Automações vazia mais simples e aviso de versão nova menor.
- Guias com imagens do gerenciador do espaço e das habilidades, e um
  tutorial novo: configurar um espaço.

## [0.20.1] - 2026-12-26

### Novidades

- Dá para parar um assistente que está conferindo: o botão Parar aparece na
  tela dele e no cartão da lista. Pausar também para a conferência em
  andamento.
- Uma conferência que trava é encerrada sozinha depois de 30 minutos, com
  aviso no sino, e as próximas voltam a rodar.
- A lista de assistentes virou cartões, com a última novidade de cada um em
  destaque.

### Melhorias

- Em telas grandes, o Chat ocupa melhor o espaço: conversa centralizada e
  os arquivos da conversa ao lado.
- Letras um pouco maiores em todo o sistema.
- A barra lateral das listas ficou um pouco mais larga, igual em todas as
  telas.

### Correções

- O sino recebe um aviso só quando há habilidades para atualizar, com a
  contagem, em vez de um aviso por habilidade.
- A ficha das habilidades do sistema mostra as instruções.
- Colar o nome de uma habilidade não mostra mais um item falso na prévia.
- Links quebrados no gerenciador do espaço, página não encontrada em
  português e vários textos que apareciam cortados.

## [0.20.0] - 2026-12-26

### Novidades

- Cada espaço ganhou um gerenciador próprio, com menu lateral e uma seção
  para cada assunto: pessoas, agentes, habilidades, conexões, arquivos,
  conhecimento, acervo, mídias e mais. A engrenagem ao lado do nome do
  espaço abre direto nele.
- Habilidades recomendadas: escolha várias numa lista de 51 e instale de
  uma vez, acompanhando o andamento de cada uma.
- Dá para instalar uma habilidade colando o nome ou o endereço dela.
- O Agentfy confere sozinho se há atualização para as suas habilidades e
  avisa no sino.
- Cada habilidade tem uma ficha com origem, versão, tamanho e histórico.
- A documentação traz a referência completa dos comandos do terminal e das
  ações disponíveis para outros programas, com todos os parâmetros.

### Melhorias

- Botões, menus e abas respondem mais rápido e sem saltos na tela.
- Telas mais limpas, sem as linhas coloridas de destaque na lateral.

## [0.19.1] - 2026-12-26

### Correções

- Quando o campo de mensagem está travado, o motivo aparece uma vez só.

## [0.19.0] - 2026-12-25

### Melhorias

- Telas mais limpas: sem sombras nem relevo, menos caixas e menos cor.
- Na conversa de um assistente, as verificações sem novidade ficam
  agrupadas numa linha só.
- Textos mais curtos e diretos em todo o sistema, com avisos de erro que
  dizem o que fazer.

## [0.18.2] - 2026-12-25

### Correções

- A atualização não falha mais quando cruza a limpeza automática. Se a sua
  falhar saindo da 0.18.0 ou da 0.18.1, repita uma vez.

## [0.18.1] - 2026-12-25

### Melhorias

- Botões e abas mais leves, sem relevo nem sombra.

## [0.18.0] - 2026-12-25

### Novidades

- **Visual novo**, em azul cobalto, com letras e botões mais nítidos.
- **Imagens e arquivos criados aparecem dentro da conversa**, com abrir em
  tela cheia, guardar em Mídias e baixar.
- **Limpeza do histórico dos assistentes**: escolha por quantos dias guardar
  (7 por padrão) ou use "Limpar agora".

### Melhorias

- Listas de Assistentes, Agentes e Projetos em linhas, com o nome inteiro.
- Telas revisadas no celular e no tablet, e telas vazias com um botão para
  começar.

## [0.17.2] - 2026-12-25

### Correções

- **O topo da conversa não corta mais o título.** Os botões do alto mostram só
  o ícone quando falta espaço.

## [0.17.1] - 2026-12-25

### Correções

- **"Nova conversa" sempre aparece no Chat**, também no celular e quando você
  está vendo todos os espaços.

## [0.17.0] - 2026-12-25

Conhecimento e Mídias ganharam a mesma tabela do Acervo, o Acervo ficou mais
seguro com muitos arquivos e a documentação cresceu.

### Novidades

- **Conhecimento e Mídias para centenas de itens.** Busca, filtros, colunas que
  você escolhe, detalhes de cada item num painel ao lado, ações em vários de
  uma vez e "Baixar a lista".
- **Mídias em grade ou em lista.** A grade tem três tamanhos de miniatura; na
  Média cabem dezenas na tela.
- **Apagar ou reenviar muitos documentos do Acervo sem travar.** A ação roda
  em segundo plano, mostra quantos já foram, pode ser cancelada e continua
  depois que o Google pede uma pausa.
- **Mover vários itens de coleção** e **mudar onde uma mídia vale** de uma vez,
  sem perder os vínculos.
- **Documentação nova:** primeiros passos, conceitos, tutoriais, casos de uso
  por área, referência e ajuda. Comece por [docs/README.md](docs/README.md).

### Melhorias

- No Modo Fácil, o Acervo esconde as escolhas técnicas.
- As dúvidas comuns de Conhecimento e Mídias ficam no botão "Ajuda".
- Item sem coleção aparece como "Sem coleção".

### Correções

- O menu do celular agora rola até o fim.
- Documentos que apareciam em dobro ou como "de fora" por engano.
- Números de tamanho que não batiam na Configuração do Acervo.
- A lista baixada protege contra células com fórmula.
- Quem não administra não vê nem apaga documentos de fora.

## [0.16.0] - 2026-12-25

O gerenciador do Acervo ficou mais completo e mais rápido com muitos arquivos.

### Novidades

- **Tudo o que está no repositório aparece.** A lista junta o que o Agentfy
  enviou e o que já estava lá, por espaço ou da conta inteira.
- **Rápido com centenas de arquivos.** Busca, filtros e ordenação respondem na
  hora, sem consultar o Google a cada clique.
- **Baixar a lista inteira.** O arquivo traz todos os documentos filtrados, com
  todos os metadados, não só a página que está na tela.
- **Marcar todos de verdade.** "Marcar todos" vale para a lista inteira, e
  apagar vários pede que você digite a quantidade.
- **Testar a chave** com um clique.
- **Perguntas guardadas.** O histórico mostra a resposta e as fontes de cada
  pergunta, mesmo dias depois.
- **Mais detalhes de cada documento:** quando mudou no Google, quantas vezes o
  envio foi tentado e qual foi o último erro.

### Correções

- Os números de documentos agora são os mesmos em toda a página.

## [0.15.0] - 2026-12-25

O Acervo agora tem uma página só dele, para você ver e cuidar de tudo o que
está guardado no Google.

### Novidades

- **Página Acervo no menu.** Fica logo depois de Conhecimento. Dono e
  administrador veem a chave, os repositórios e os documentos no mesmo lugar.
- **Lista para muitos arquivos.** Busca, filtros, ordenação, colunas que você
  escolhe, seleção de vários de uma vez e "Baixar a lista".
- **Tudo sobre cada documento.** Um clique na linha mostra de onde veio, quem
  enviou, o identificador no Google e todos os metadados, com botão de copiar.
- **Chave do Google em destaque.** Na primeira vez, a página abre no campo da
  chave, com os três passos para conseguir uma.
- **Envio com fila.** Arraste vários arquivos e acompanhe o andamento no canto
  da tela.

### Mudanças

- A aba "Gerenciar o acervo" saiu de Conhecimento. O endereço antigo leva à
  página nova.

## [0.14.0] - 2026-12-25

Esta versão cuida do que a IA sabe sobre a sua empresa: você conta uma vez,
guarda o que importa e pergunta aos seus próprios arquivos.

### Novidades

- **Conte sobre a empresa uma vez.** No primeiro uso de um espaço, o Agentfy faz
  poucas perguntas: o que a empresa faz, para quem vende, como fala. A IA passa
  a saber disso em todo trabalho.
- **Conhecimento.** Um lugar para os preços, as regras e os combinados. Cada item
  tem resumo, conteúdo, perguntas e respostas e links, e guarda o material
  original ao lado.
- **Guardar como conhecimento.** Em qualquer conversa, projeto, assistente,
  automação ou artefato, um botão resume o que foi dito. Você revisa antes de
  guardar.
- **A IA acha sozinha o que precisa.** Ao começar um trabalho, o Agentfy sugere
  os itens que têm a ver com o pedido.
- **Mídias.** Uma biblioteca para logos, prints e fotos, com uma frase dizendo
  para que serve cada um. A IA recebe a imagem e sabe o que ela é.
- **Um botão só para anexar.** "Anexar" traz conhecimento, mídias e arquivos do
  computador para a conversa.
- **Perguntar aos seus arquivos.** A aba "Perguntar" procura no que está
  guardado e mostra de onde veio cada trecho, sem internet e sem conta nenhuma.
- **Acervo.** Para respostas escritas, ligue o Acervo: ele usa o Gemini File
  Search, do Google, com uma chave que você cadastra. A tela avisa o que sai da
  sua máquina, e um gerenciador mostra tudo o que está guardado lá. Esta parte
  ainda não foi testada com uma conta real do Google.

### Mudanças

- "Bases" e "kits" agora se chamam **Coleções**.
- O menu do Modo Fácil ficou mais curto. Terminais, Folha de ponto, Números e
  Aprendizados aparecem só no Modo Avançado.

## [0.13.0] - 2026-12-25

Esta versão é para quem não é técnico: mais agentes prontos, telas mais simples
e mais explicação na tela.

- **322 agentes prontos, em vinte áreas.** Programação, redes sociais, conteúdo,
  vídeo, imagens, financeiro, jurídico, vendas, atendimento, gestão, mentores e
  outras. Cada agente tem foto e uma ficha pronta para usar. Veja o
  [catálogo](docs/catalogo.md).
- **Agentes nos assistentes.** Um assistente usa até cinco agentes, em ordem.
  Ele age como uma pessoa só, com o que todos sabem; quando dois discordam, vale
  o que vem primeiro.
- **Gmail, agenda e outras ferramentas.** Dezesseis agentes trabalham dentro das
  ferramentas que você já usa, pelo Composio. A ligação fica em Configurações ›
  Conexões, com um clique. O guia
  [Ligar outras ferramentas](docs/integracoes.md) mostra o caminho.
- **Criar ficou mais simples.** As telas de nova conversa, projeto, assistente e
  automação fazem uma pergunta, mostram exemplos para tocar e dizem o que vai
  acontecer depois. No Modo Fácil o sistema decide o que é técnico; no Modo
  Avançado você ajusta tudo.
- **Editor de agentes refeito.** No Modo Fácil, uma tela só, com três níveis
  prontos para dizer quanto o agente faz sozinho. No Modo Avançado, sete
  assuntos com todos os campos.
- **"Todos os espaços" é só para ver.** Você enxerga tudo de uma vez; para criar
  ou mexer, escolhe um espaço. Abrir um item já entra no espaço dele.
- **Dúvidas comuns.** Uma lateral com perguntas e respostas acompanha as telas
  de criação, o editor de agentes e a página do assistente.

## [0.12.0] - 2026-12-24

O Agentfy ganha quatro jeitos de trabalhar com IA, e você escolhe o que
combina com cada trabalho. O guia
[Jeitos de trabalhar](docs/jeitos-de-trabalhar.md) explica quando usar cada um.

- **Chat.** Conversas avulsas, como num aplicativo de conversa com IA. Cada
  uma guarda o histórico, os arquivos e os artefatos numa pasta própria, e
  você volta a ela quando quiser. Os anexos que você envia chegam ao
  programa de IA. Numa pasta nova, a pergunta "confia nesta pasta?" do
  programa aparece na tela para você responder.
- **Projetos.** Para um assunto que dura. Um projeto reúne arquivos, várias
  conversas que dividem a mesma memória, agentes e automações.
- **Assistentes.** Um assistente acorda de tempos em tempos, faz as
  verificações que você definiu e conta o que achou, sempre na mesma
  conversa. Cada verificação começa em "só avisar"; você libera "pode agir
  sozinho" uma a uma. "Só avisar" é uma orientação firme à IA, não uma trava
  do sistema.
- **Automações.** É o novo nome das tarefas: trabalhos com etapas, agenda e
  entrega. O comando `agentfy automations` faz o mesmo que `agentfy tasks`,
  que continua funcionando.
- **Vários agentes juntos.** Uma automação, ou uma etapa dela, pode ter até
  cinco agentes trabalhando ao mesmo tempo, com o gasto de cada um. Em
  Configurações você define quantos agentes podem rodar juntos no
  computador; o padrão é quatro.
- **Biblioteca de conhecimento.** Bases com textos, imagens e PDFs que você
  liga a uma conversa, um projeto, um assistente, uma automação ou um agente.
- **Aprendizados da semana.** A IA anota o que aprendeu nos trabalhos. Você
  revisa, corrige ou descarta, e só o que foi revisado orienta os próximos.
- **Catálogo de agentes e de tipos de artefato.** Este repositório passa a
  ter 56 agentes prontos e 15 tipos de artefato, que você instala pela tela.
  O guia [Catálogo](docs/catalogo.md) mostra como usar, e o
  [CONTRIBUTING](CONTRIBUTING.md) ensina a enviar o seu por pull request.
- **Menu novo.** O menu agrupa os quatro jeitos, o botão "Novo" abre
  qualquer um deles e a Visão Geral mostra o que está acontecendo em cada um.
- **Endereço novo.** Este repositório passou a se chamar
  `promovaweb/agentfy`. O endereço antigo redireciona, e quem já instalou
  continua recebendo as atualizações.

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
