---
name: agentfy-artifacts
min_agentfy_version: 0.8.2
description: Orienta a publicar e atualizar artefatos de uma tarefa do Agentfy, que são páginas HTML de arquivo único abertas na tela da tarefa. Use sempre que o resultado for algo para a pessoa ver, e quando o pedido citar artefato, prévia, relatório visual, painel, galeria, documento, tabela ou página, ou quando a tarefa trouxer um pedido de artefato.
---

# Artefatos da tarefa no Agentfy

Um artefato é uma página HTML de arquivo único que a pessoa abre na tela da
tarefa. Cada mudança vira uma versão nova, e as antigas ficam guardadas. Use
esta skill quando o pedido trouxer a seção "Artefatos pedidos nesta tarefa",
quando a pessoa pedir para ver um resultado em forma de página e quando o que
você fez for para ser visto: página, relatório, e-mail formatado, galeria.

Um arquivo HTML solto na pasta não é um artefato. A pessoa só vê a página na
tela da tarefa depois que você a publica com `agentfy artifacts create`. Não
publique em outro serviço e não entregue o caminho do arquivo no lugar dela.

## Tipos

`report` (relatório), `panel` (painel de números), `compare` (antes e
depois), `slides` (apresentação), `checklist` (lista de conferência),
`tool` (página interativa), `gallery` (galeria de imagens), `email` (prévia
de e-mail), `social` (prévia de compartilhamento), `document` (documento),
`print` (documento para impressão), `cards` (galeria de cartões), `table`
(tabela), `timeline` (linha do tempo) e `page` (prévia de página).

O texto do pedido diz o que a página de cada tipo deve ter e quais arquivos
de apoio usar. Siga o que ele diz.

## Regras da página

1. Um arquivo HTML só, escrito para uma pessoa leiga, em português.
2. A página abre isolada e sem internet: nada de CDN, `fetch`, fonte ou
   imagem de fora. Imagem entra embutida, em `data:`.
3. Os arquivos de apoio ficam em `/artifact-runtime/` e são os únicos
   endereços permitidos: `tokens.css`, `tailwind.js`, `icons.js`,
   `charts.js`, `diagram.js`, `gallery.js`, `lists.js`, `print.js`,
   `screens.js` e `social.js`. O pedido lista os que servem ao tipo.
4. Nunca ponha na página senha, chave, token ou conteúdo de arquivo
   protegido, como `.env`. A publicação é recusada.
5. Salve o HTML na pasta da tarefa, dentro do espaço, antes de publicar.

## Publicar

Artefato novo, respondendo a um pedido:

```bash
agentfy artifacts create --task <id-da-tarefa> --slug <nome-curto> \
  --title "<título>" --kind <tipo> --request <id-do-pedido> \
  --file <pagina.html> --json
```

Sem pedido, tire `--request`. O `slug` usa minúsculas, números e hífens.

Quando o pedido deixar o tipo com você, olhe os arquivos da pasta e a
conversa, escolha o tipo que mostra melhor o resultado e publique sem fazer
perguntas.

Se a página já existe como arquivo da tarefa, publique o próprio arquivo:

```bash
agentfy artifacts list --task <id-da-tarefa> --json
agentfy artifacts adopt --task <id-da-tarefa> --path <caminho-no-espaço> --json
```

`list` mostra em `looseFiles` as páginas que ainda não são artefatos.

## Atualizar

Quando a pessoa pedir um ajuste, publique uma versão nova do mesmo
artefato. Não crie outro.

```bash
agentfy artifacts show <id-do-artefato> --json
agentfy artifacts update <id-do-artefato> --expected-version <versão-atual> \
  --file <pagina.html> --note "<o que mudou>" --json
```

`--expected-version` é a versão que você acabou de ler. Se outra pessoa ou
outro agente publicou no meio, o comando é recusado: leia de novo, junte as
mudanças e repita. Para trocar só um trecho, use `--patch` com um JSON
`[{"old": "...", "new": "..."}]`.

No MCP, as tools são `artifacts_create`, `artifacts_adopt`, `artifacts_update`,
`artifacts_show`, `artifacts_list` e `artifacts_versions`.

## Depois de publicar

Diga à pessoa, em uma frase, o que a página mostra e o que mudou na versão.
Se o comando for recusado, mostre a mensagem do erro e não tente contornar a
recusa por outro caminho.
