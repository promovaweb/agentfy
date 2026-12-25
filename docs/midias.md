# Mídias: biblioteca de logos, prints e imagens

**Mídias** é o lugar onde você guarda logos, prints de tela, imagens, PDFs,
vídeos e áudios para usar de novo em conversas, projetos, assistentes,
automações e agentes — sem precisar reenviar o mesmo arquivo toda vez.

## Onde os arquivos ficam

- **Mídias do espaço**: salvas em `<pasta do espaço>/midias/`. Ficam disponíveis
  para quem tem acesso àquele espaço.
- **Mídias gerais**: salvas em `~/.agentfy/midias/` (ou `<AGENTFY_HOME>/midias/`).
  Valem em todos os espaços e só donos e administradores podem criar, editar ou
  apagar.

O arquivo no disco é a fonte de verdade. Se alguém apagar o arquivo por fora do
Agentfy, a lista continua abrindo normalmente e marca o item como **sumiu**,
para você poder reenviar.

## Tipos aceitos e segurança

O sistema aceita **PNG, JPEG, WebP, GIF, SVG, PDF, MP4, WebM, MP3 e WAV**,
conferindo o tipo pelo conteúdo do arquivo (não só pela extensão).

- Limite de tamanho por arquivo e cota por espaço seguem os mesmos limites de
  anexos.
- Arquivos **SVG** com código ativo (`<script>`, eventos inline ou objetos
  embutidos) são recusados no envio e, quando válidos, são servidos de forma
  inerte (`Content-Security-Policy` restritiva e `X-Content-Type-Options: nosniff`).
- Enviar ou copiar o mesmo conteúdo (mesmo `sha256`) no mesmo alcance não
  duplica: o sistema devolve a mídia já existente.

## Na interface web

No menu lateral, **Mídias** (`/media`) fica no grupo **O que foi produzido**,
logo após **Arquivos**. O cabeçalho reúne **Enviar mídia** e o botão **Ajuda**,
que abre as dúvidas comuns em painel lateral sob demanda.

- **Grade de miniaturas (padrão) e Lista**: a grade de miniaturas continua sendo
  a visão padrão para reconhecer logos e prints de relance, agora paginada para
  centenas de itens mostrando o total filtrado (por exemplo, "120 de 340
  mídias"). O alternador **Grade | Lista** no alto fica salvo no navegador. Na
  Grade, o seletor **Grande | Média | Pequena** muda o tamanho das miniaturas e
  também fica salvo. A **Média** é o padrão: cabem dezenas de miniaturas na
  tela, com o nome em uma linha, e o **Para que serve** aparece ao passar o
  mouse ou no painel. A **Grande** mostra o cartão completo. Na
  visão **Lista**, a tabela densa exibe miniatura pequena, nome, **Para que
  serve**, tipo, tamanho, dimensões, onde vale (**Deste espaço** ou **Todos os
  espaços**), etiquetas e data de mudança, com **Mostrar colunas** para o
  restante dos metadados e **Baixar a lista** em CSV.
- **Busca, filtros e ações em lote nos dois modos**: a mesma busca e os mesmos
  filtros em linha com contagem (**Tipo**, **Onde vale** e **Etiqueta**) valem
  na Grade e na Lista. Ao passar o mouse na miniatura (Grade) ou marcar linhas
  (Lista), a barra de lote oferece **Etiquetar**, **Mover alcance** (entre
  **Só deste espaço** e **Todos os espaços**, para dono e administrador) e
  **Apagar** (exigindo digitar a quantidade quando forem mais de cinco mídias),
  com progresso item a item. **Mover alcance** é uma operação só no servidor: a
  mídia continua com o mesmo identificador e ligada a tudo o que já a usava. O
  servidor recusa quando a mídia está em uso em outro espaço ou quando o destino
  já tem o mesmo arquivo.
- **Enviar com "Para que serve"**: clique em **Enviar mídia** ou solte vários
  arquivos em qualquer lugar da página. O nome vem do arquivo e você já pode
  escrever **Para que serve** na hora — é essa frase que a IA lê para saber
  quando usar o arquivo. Se o conteúdo já existir, o sistema avisa **"Você já
  tem esta mídia"** e abre a existente.
- **Detalhes e metadados copiáveis**: ao clicar numa mídia (na Grade ou na
  Lista), abre o painel da direita com a imagem ou prévia grande, ações
  (**Baixar**, **Copiar caminho**, **Trocar arquivo**, **Enviar ao acervo**
  quando aplicável e **Apagar** com lista de onde está em uso), logo abaixo
  todos os metadados em chave e valor, em blocos que recolhem, com cópia linha
  a linha e **Copiar tudo**, e depois a edição de nome, **Para que serve** e
  etiquetas e **Onde é usada** com links clicáveis.
- **Todos os espaços só para ver**: quando o seletor do topo está em **Todos os
  espaços**, a tela lista e abre as mídias para consulta e download, sem enviar,
  editar, mover alcance nem apagar.

## Guardar a partir de outro lugar

Você pode usar **Guardar em Mídias** para copiar sem alterar o arquivo original:

- um anexo de automação;
- um anexo de conversa;
- um arquivo que já está na pasta do espaço (página **Arquivos**);
- a imagem de um artefato.

O diálogo pede nome, **Para que serve**, etiquetas e se a mídia vale **Só deste
espaço** ou em **Todos os espaços** (opção disponível para dono e
administrador).

## Ligar mídias ao trabalho

Uma mídia pode ser ligada a uma **conversa**, **projeto**, **assistente**,
**automação** ou **agente** usando o seletor de Mídias (que também permite
enviar uma mídia nova sem sair da tela):

- Apenas mídias que valem no espaço entram no trabalho.
- No **Modo Fácil**, o botão de Mídias aparece na caixa de mensagem do Chat e
  nas páginas de projeto, assistente, automação e agente; na tela de criação de
  automação, o bloco de Mídias fica no **Modo Avançado**.
- O programa de IA recebe o caminho do arquivo dentro da pasta de trabalho junto
  com o nome, a descrição ("Para que serve") e as etiquetas, por exemplo:
  `logo-horizontal.png: logo da padaria, fundo claro [etiquetas: logo, marca]`.
- Você pode conferir exatamente o que a IA vai receber abrindo
  **O que a IA vai receber** nas telas ou usando o `prompt-preview` da conversa
  ou da automação.

## Pelo terminal e por MCP

- **CLI**: `agentfy media list|show|add|import|update|replace|remove|link|unlink|links|preview`
  (todos aceitam `--json`). `agentfy media update <id> --all-spaces` ou
  `--space <id>` muda onde a mídia vale, sem trocar o identificador. Veja os detalhes em [Comandos](comandos.md).
- **MCP**: tools `media_list`, `media_show`, `media_add`, `media_import`,
  `media_update`, `media_replace`, `media_remove`, `media_links_show`,
  `media_links_set`, `media_link`, `media_unlink`, `media_links_preview`,
  `chat_prompt_preview`, `projects_prompt_preview` e `assistants_prompt_preview`.
  Veja a lista completa em [Comandos](comandos.md).
