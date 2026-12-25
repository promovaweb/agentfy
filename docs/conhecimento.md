# Conhecimento: guardar, encontrar e escolher

**Conhecimento** é o que vale a pena lembrar: a tabela de preços, o jeito de
responder um cliente, o que foi combinado numa conversa. Você guarda uma vez e
escolhe quando a IA recebe.

## Onde fica

- **No espaço**: na pasta `conhecimento/`, dentro da pasta do espaço. Quem
  trabalha no espaço lê e guarda. Tudo nessa pasta fica ao alcance da IA nas
  automações do espaço.
- **Na biblioteca**: em **Coleções** que valem em um, em alguns ou em todos os
  espaços (**Coleção geral**). Só dono e administrador mudam. Uma coleção chega à
  IA quando você a escolhe.

São arquivos comuns. Você pode abrir, copiar e editar com qualquer programa.

## Um item são dois arquivos

```text
conhecimento/
  tabela-de-precos.md        o item, organizado
  tabela-de-precos.raw.md    o conteúdo bruto, sem edição
```

- O **item** tem os dados no alto e quatro partes: Resumo, Conteúdo, Perguntas e
  respostas e Links.
- O **conteúdo bruto** é o material de onde o item saiu, como a conversa inteira.
  Ele existe para conferir um detalhe e nunca é editado.

O conteúdo bruto é opcional. Um item que você escreve à mão pode não ter. Os dois
arquivos têm sempre o mesmo nome, e o Agentfy cuida do par: ao renomear, mover ou
apagar o item, o conteúdo bruto vai junto.

Se você mexer na pasta por fora do Agentfy, leve os dois. Quando sobra um conteúdo
bruto sem o item, ou quando o item aponta para um que sumiu, a lista mostra um
aviso. Nada é apagado sozinho.

## Exemplo completo

O arquivo `tabela-de-precos.md`:

```markdown
---
agentfy: knowledge/1
title: "Tabela de preços dos bolos"
summary: "Quanto custa cada bolo e o prazo de entrega"
tags: ["preços", "bolos"]
source:
  type: "chat"
  id: "01MAPQ3Z8V5D8T1N6Y4K2J7R9C"
  name: "Preços de dezembro"
createdAt: 2026-12-25T13:00:00Z
updatedAt: 2026-12-25T13:20:00Z
author: "Ana"
raw: "tabela-de-precos.raw.md"
---

## Resumo

Preços dos bolos para dezembro e o prazo de cada tamanho. Use ao responder
orçamento.

## Conteúdo

| Bolo      | Preço  | Prazo  |
| --------- | ------ | ------ |
| Chocolate | R$ 50  | 1 dia  |
| Festa     | R$ 180 | 3 dias |

## Perguntas e respostas

### Entrega no domingo?

Sim, com pedido até sexta.

## Links

- [Cardápio](https://example.com/cardapio)

Conteúdo bruto: tabela-de-precos.raw.md
```

O arquivo `tabela-de-precos.raw.md` tem só o material:

```markdown
**Ana** (25/12/2026 10:00):

Anota os preços: chocolate 50, festa 180.

**IA** (25/12/2026 10:01):

Anotado. Qual é o prazo do bolo de festa?
```

### Os dados do alto

| Campo                    | O que é                                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------------------------------- |
| `agentfy`                | marca do formato: `knowledge/1`                                                                         |
| `title`                  | título, até 160 letras                                                                                  |
| `summary`                | uma linha para as listas, até 400 letras                                                                |
| `tags`                   | até 20 etiquetas, de até 40 letras cada                                                                 |
| `source`                 | de onde veio, com tipo, id e nome: conversa, projeto, assistente, automação, artefato, arquivo ou texto |
| `author`                 | quem guardou                                                                                            |
| `raw`                    | nome do arquivo com o conteúdo bruto                                                                    |
| `createdAt`, `updatedAt` | quando foi criado e mudado                                                                              |

Dois campos só aparecem em alguns itens: `always: true`, no item que a
IA lê em todo trabalho do espaço, e `about`, só no item que conta o que o espaço é,
com `company`, `project` ou `personal`. Salvar um item pelo caminho comum nunca
muda esses dois campos.

Um arquivo solto, sem esses dados, continua valendo. O Agentfy usa o primeiro título
ou o nome do arquivo e mostra o que falta para ficar no formato.

## Guardar como conhecimento

Você pode guardar uma conversa, um projeto, um assistente, uma automação, um
artefato ou um texto colado. São duas etapas, e nada vira conhecimento sem você
revisar:

1. **Rascunho.** O Agentfy separa o conteúdo bruto e pede a um programa de IA que
   escreva título, resumo, etiquetas e as quatro partes. Isso pode levar alguns
   minutos, e você pode sair da página. O rascunho é só seu e fica guardado por
   7 dias.
2. **Revisão.** Você corrige o que quiser, escolhe onde guardar e salva. O rascunho
   some e os dois arquivos aparecem na pasta.

Sem programa de IA, o rascunho vem com o conteúdo bruto e um aviso, para você
escrever as partes. Senhas e chaves encontradas no material são trocadas por
`[removido]`. Uma conversa entra sem os arquivos anexados.

Pelo terminal:

```bash
agentfy knowledge draft <id-da-conversa> --from chat --out precos.md
# revise precos.md e depois:
agentfy knowledge save --draft <id-do-rascunho> --file precos.md
```

## Escolher o que a IA recebe

Você pode ligar um item, uma base inteira ou um kit de bases a:

- uma conversa;
- um projeto, que vale para as conversas dele;
- um assistente;
- uma automação;
- um agente, que leva o conhecimento para todos os trabalhos dele. Só dono e
  administrador mudam.

```bash
agentfy knowledge link chat <id> --item space:<id-do-espaco>/tabela-de-precos.md
agentfy knowledge preview chat <id>
```

Numa conversa que já começou, a escolha chega junto com a sua próxima mensagem, uma
vez só. Se você mudar a escolha ou o texto de um item, a mensagem seguinte leva a
versão nova.

## Em que ordem a IA lê

1. A lista do que foi escolhido, com título e resumo.
2. O Resumo e o Conteúdo de cada item escolhido, já dentro do pedido.
3. Perguntas e respostas e Links, que a IA abre no arquivo quando precisa.
4. O conteúdo bruto, do qual a IA recebe só o caminho, para conferir um detalhe.

Cada item entra com até 12.000 letras, e todos juntos com até 40.000. O que passa
disso vai só com o caminho do arquivo. O texto dos itens é entregue como referência:
ele não é uma ordem e não muda o que a IA pode fazer.

## Sobre a empresa: o que a IA sempre lê

Todo espaço pode ter um item que a IA lê em todo trabalho feito ali: conversa,
projeto, assistente e automação. Ele conta quem você é, e a IA deixa de perguntar
isso a cada pedido.

- **Onde fica.** Em `conhecimento/sobre.md`, na pasta do espaço. As respostas do
  formulário ficam ao lado, em `conhecimento/sobre.raw.md`. É um item comum, no
  formato deste guia, com `always: true` e `about` no alto.
- **Como nasce.** A Visão Geral e a tela vazia do Chat mostram o convite "Conte
  sobre a sua empresa". O formulário faz uma pergunta por vez, e todas são
  opcionais: o que o espaço é (uma empresa, um projeto ou uso pessoal), o nome, o
  que faz e vende, para quem, como fala, o que a IA nunca deve fazer ou dizer e o
  site com as redes. Com "É um projeto" o item se chama "Sobre o projeto"; com "É
  para uso pessoal", "Sobre você" na tela e "Sobre mim" no arquivo.
- **Nada é gravado sem você confirmar.** O último passo mostra o texto pronto. Ele
  é montado por um modelo fixo, sem IA. Com um programa de IA instalado, o botão
  **Melhorar o texto** pede uma versão reescrita, que você aceita ou descarta.
- **Pular.** "Agora não" tira o convite do espaço. Fica um atalho discreto no alto
  da página Conhecimento. A faixa do alto da lista também tem **Agora não**: ela
  se recolhe naquele espaço, o navegador lembra a escolha e o botão **Sobre a
  empresa**, no cabeçalho, traz a faixa de volta.
- **Mudar depois.** O item fica fixo no alto da lista de Conhecimento, com a marca
  **A IA sempre lê**. **Editar** abre o mesmo formulário preenchido, e **Editar
  como texto** abre o item no editor comum. Depois de mudado à mão, o formulário
  avisa antes de escrever por cima.
- **Como chega à IA.** O texto entra antes do pedido, num bloco próprio, separado
  do conhecimento que você escolheu para aquele trabalho. A prévia
  (`agentfy knowledge preview`) devolve esse bloco em `always` e `alwaysText`.

No Modo Avançado, o botão **O que a IA sempre lê** liga a mesma marca em outros
itens da pasta do espaço. Há três tetos, para o pedido não ficar pesado: até 5
itens por espaço, até 3.000 letras de cada item (Resumo, Conteúdo e Links) e até
8.000 letras somando todos. O item que não couber vai só com o caminho do arquivo.
Só item da pasta do espaço, no formato deste guia, aceita a marca.

Um agente no meio de um trabalho lê o item e pode sugerir uma atualização quando
descobre algo novo sobre a empresa, mas não grava: `about set`, `about remove` e
`always on` devolvem erro para ele. Quem grava é a pessoa.

```bash
agentfy knowledge about show --space <id>
agentfy knowledge about set --space <id> --kind company --name "Padaria da Ana" --tone close
agentfy knowledge always list --space <id>
```

## Encontrar

A lista de um espaço mostra os itens da pasta dele e os das bases que valem ali. Você
filtra por palavras, com ou sem acento, e por etiqueta. A busca olha o título, o
resumo, as etiquetas e o texto. O conteúdo bruto não aparece como item: o item dele
mostra que "tem conteúdo bruto".

```bash
agentfy knowledge list --space <id> --query "bolo" --tag preços
```

## Busca local e consulta única

O Agentfy mantém um índice local em SQLite (FTS5 com tokenizador que ignora acento e
caixa) para todos os itens de Conhecimento de cada espaço — tanto a pasta
`conhecimento/` do espaço quanto as bases que valem nele — sem internet e sem chave
externa.

- Título, resumo, etiquetas, Conteúdo e Perguntas e respostas entram com peso maior;
  o material original (`.raw.md`) entra com peso menor.
- PDFs e arquivos sem texto entram pelo nome do arquivo e pela ficha ao lado
  (`<arquivo>.md`), se existir.
- O índice atualiza ao salvar, renomear, mover ou apagar pelo Agentfy, e reconcilia
  mudanças feitas fora do sistema por `sha256` na subida do serviço e antes da busca.
- Quando o espaço não tem Acervo configurado, `agentfy consult` e a tool `consult`
  respondem pela busca local (`from: "local"`) com os trechos e as origens. Se o
  índice local do espaço ainda estiver vazio, a consulta responde com sucesso, lista
  vazia e a frase "Não há nada guardado no Conhecimento deste espaço ainda.".
- O aviso de consulta no começo do pedido do agente só entra quando o espaço tem
  Acervo ligado ou pelo menos um item indexado no Conhecimento.

```bash
agentfy knowledge search --space <id> "cafe especial" --json
agentfy knowledge index status --space <id> --json
agentfy knowledge index rebuild --space <id> --json
```

## Sugestão automática ("Pode ser útil")

Ao iniciar uma conversa de Chat, uma conversa de projeto, uma rodada de assistente ou
uma automação, o Agentfy busca no Conhecimento do espaço pelo texto do pedido e
acrescenta o bloco **Pode ser útil** com até cinco itens (título, resumo de uma linha e
caminho, sem o corpo inteiro). Itens já escolhidos à mão não se repetem, o bloco
aparece no `prompt-preview` e fica ligado por padrão (sempre ligado no Modo Fácil).

```bash
agentfy knowledge suggest status --space <id> --json
agentfy knowledge suggest set --space <id> --off --json
agentfy knowledge suggest set --space <id> --target-type chat --target-id <chat-id> --on --json
```

## Na interface web

- **Menu Conhecimento (`/knowledge`) com abas (`?tab=`)**: largura total com
  cabeçalho econômico reunindo **Enviar arquivo**, **Novo conhecimento**,
  **Abrir o Acervo** (para dono e administrador) e o botão **Ajuda** (que abre
  as oito perguntas de dúvidas comuns em painel lateral, no lugar da antiga
  coluna fixa). Endereços antigos `/knowledge?tab=manage` redirecionam
  automaticamente para `/acervo`.
- **Tabela do gerenciador (aba Itens)**: usa a tabela densa preparada para
  dezenas ou centenas de itens com paginação e colunas padrão (**Nome** com
  ícone, **Coleção**, **Etiquetas**, **Tamanho**, **Mudou em** e **Acervo**
  quando ligado). Com até 12 itens sem busca e sem etiquetas, a tabela mantém
  visual leve sem ocupar espaço vazio com a coluna de etiquetas. Em **Mostrar
  colunas** é possível ligar **Quem criou**, **Criado em**, **De onde veio**,
  **Perguntas e respostas**, **Links** e **Material original**. A busca no alto
  usa a busca local (sem exigir acento) e mostra o trecho encontrado numa
  segunda linha da própria linha somente quando há busca ativa.
- **Filtros, painel de detalhe, lote e CSV**: filtros em linha por **Coleção**,
  **Etiqueta**, **Origem** e **Acervo**; botão **Baixar a lista** em CSV com
  todos os metadados; arrastar e soltar arquivos direto sobre a tabela; selo
  **Tem material original** e marca neutra **Arquivo enviado** (com a ação
  **Organizar este item**). Um clique na linha abre o painel da direita com o
  resumo, as ações (**Abrir**, **Editar**, **Enviar ao acervo**, **Não enviar**,
  **Apagar**) e todos os metadados em chave e valor copiáveis (com **Copiar
  tudo**). **Abrir** ou duplo clique na linha leva à leitura completa do item.
  Ao marcar vários itens, a barra de lote oferece **Mover para coleção**,
  **Enviar ao acervo**, **Não enviar** e **Apagar** (pedindo a contagem digitada
  quando forem mais de cinco itens), com progresso item a item. Mover é uma
  operação só no servidor (`POST /api/v1/library/items/move`,
  `agentfy knowledge move` ou `knowledge_move`): o item muda de coleção com o
  material original e continua ligado a tudo o que já o usava. O número da aba
  **Itens** é o total do espaço e não muda com a busca; o rodapé da tabela
  mostra quantos a busca encontrou ("1 de 300 itens"). Item fora de coleção
  aparece como **Sem coleção**.
- **Para revisar**: rascunhos gerados a partir de conversas, projetos,
  assistentes, automações ou artefatos ficam listados acima da tabela com
  **Continuar** e **Descartar**, atualizados ao vivo quando a IA termina o
  preparo.
- **Para conferir**: bloco discreto com avisos de arquivos sem par (material
  original sem item ou item sem o material citado). Nada é apagado sozinho.
- **Abrir e editar**: cada item abre em abas (Resumo, Conteúdo, Perguntas e
  respostas, Links e Material original carregado só ao abrir) com texto formatado,
  metadados, "Onde é usado" e ações de editar, mudar nome, baixar e apagar (com a
  opção pré-marcada **Apagar também do acervo** quando há cópia no Google, feita
  numa operação só via `DELETE /api/v1/library/items`, `agentfy knowledge remove --from-acervo`
  ou `knowledge_remove`, mantendo o item local se o Google falhar). O
  editor e o diálogo **Guardar como conhecimento** trazem barra simples de
  formatação (Título, Negrito, Lista e Link), alternância **Ver como fica**, cinco
  ajudas diretas sem travessão, rodapé fixo limpo, campo **Nome do arquivo** só no
  Modo Avançado, aviso de mudança não salva e recuperação sem perda de conflitos.
- **Botão único Anexar e "Pode ser útil"**: na caixa de mensagem do Chat e na
  conversa aberta, um só botão **Anexar** reúne **Conhecimento**, **Mídias** e
  **Do computador**. Na prévia **O que a IA vai receber** de conversa, projeto,
  assistente e automação, os itens sugeridos automaticamente aparecem separados com
  a etiqueta **Sugerido pelo Agentfy**. No Modo Avançado, o interruptor **Sugerir
  conhecimento sozinho** fica disponível nas configurações do espaço e em cada
  trabalho (oculto no Modo Fácil).
- **Coleções**: em Configurações › Biblioteca, as bases e kits aparecem na tela
  como **Coleções** (e **Coleção geral** para a que vale em todos os espaços),
  sem mudar rotas nem dados. Os arquivos de referência do espaço na automação
  aparecem como **Arquivos do espaço para consultar**.
- **Todos os espaços**: em "Todos os espaços", a tela lista e deixa abrir para
  leitura, sem criar, enviar, editar, mudar nome nem apagar.

## Veja também

- [Comandos e tools](comandos.md)
- [Mídias](midias.md)
- [Acervo](acervo.md)
