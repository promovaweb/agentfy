# Acervo

O **Acervo** guarda os arquivos de um espaço num lugar onde você e os agentes
fazem perguntas. Em vez de abrir dez documentos para achar um preço, você pergunta
"quanto custa o croissant?" e recebe a resposta, os trechos e o nome dos arquivos de
onde ela saiu.

Cada espaço tem o seu Acervo. Quem não vê o espaço também não vê o Acervo dele.

## Antes de enviar o primeiro arquivo

O Acervo usa o File Search da API do Gemini, do Google. **Os arquivos enviados saem
desta máquina e ficam guardados no Google**, na conta da sua chave, até você apagar.

- Numa conta sem cobrança ativa, o Google usa o conteúdo para melhorar os produtos
  dele, e pessoas podem ler.
- Com cobrança ativa, o conteúdo não é usado para isso.
- Não envie senhas, dados pessoais nem material confidencial numa conta gratuita.

Quem administra lê e aceita este aviso uma vez por espaço. Sem o aceite, nada é
criado na conta do Google e nada sai. O
Agentfy também recusa arquivo que parece ter senha ou chave. Confira mesmo assim,
porque nenhuma verificação pega tudo.

## Preparar

Quem faz estes passos é dono ou administrador da instalação.

1. Entre no [Google AI Studio](https://aistudio.google.com/apikey) com a conta que
   vai guardar os arquivos.
2. Crie uma chave de API e copie. Se for usar com material da empresa, ative a
   cobrança do projeto dessa chave.
3. Guarde a chave no Agentfy. Rode o comando abaixo, cole a chave, aperte Enter e
   depois Ctrl+D:

   ```bash
   agentfy acervo key set --stdin
   agentfy acervo key test
   ```

   A chave é conferida com o Google e fica cifrada. Ela não aparece de novo em
   nenhuma tela, comando ou registro. `agentfy acervo key test` verifica se a
   chave guardada continua valendo, com resposta clara para chave recusada, sem
   permissão ou sem rede.
4. Aceite o aviso de privacidade e ligue o Acervo do espaço (nada é criado no Google antes do aceite):

   ```bash
   agentfy acervo accept-notice <space-id>
   agentfy acervo enable <space-id>
   ```

`agentfy spaces list` mostra o `<space-id>`. Um espaço pode ter a chave dele, com
`agentfy acervo key set --space <space-id> --stdin`. Ela vale no lugar da chave geral.

## Manter o Conhecimento no Acervo

Cada espaço tem um botão, "Manter o Conhecimento deste espaço no Acervo". Ligado,
todo item da pasta `conhecimento/` que entrar ou mudar vai sozinho, em segundos. Se o
Google não responder, o Agentfy tenta de novo sem você pedir.

```bash
agentfy acervo set <space-id> --keep-knowledge
agentfy acervo knowledge list <space-id>
```

Um item que não deve sair da máquina recebe a marca **não enviar**:

```bash
agentfy acervo knowledge exclude <space-id> space:<space-id> precos.md
```

- A marca impede os próximos envios. O que já está no Google continua lá até você
  apagar.
- Apagar do Acervo um item do Conhecimento também coloca a marca. Sem ela, o item
  voltaria sozinho.
- Um item apagado da pasta `conhecimento/` continua no Google. A lista mostra que a
  origem sumiu, e você decide se apaga.
- O conteúdo bruto (`precos.raw.md`) não vai sozinho. Ele vai quando você envia o item
  com `--include-raw`. Depois disso, é atualizado junto.
- As bases da biblioteca, que valem em vários espaços, não vão sozinhas.
- Imagens da pasta ficam de fora.
- Para parar, use `agentfy acervo set <space-id> --keep-knowledge=false`. O que
  estava na fila é cancelado.

O envio automático é feito pelo servidor. Com o Agentfy fechado, ele espera.

## Enviar outros arquivos

O que está fora do Conhecimento só vai quando alguém pede. Qualquer pessoa do espaço
pode enviar:

```bash
agentfy acervo send <space-id> --path contratos/2026.pdf --tag contratos
agentfy acervo send <space-id> --file ~/Documentos/tabela.xlsx
agentfy acervo send <space-id> --base <base-id>=marca/voz.md
agentfy acervo send <space-id> --artifact <artifact-id>
agentfy acervo send <space-id> --media <media-id>
```

Cada arquivo pode ter até 100 MB, e um Acervo tem até 1.000 arquivos. Áudio, vídeo e
imagem de Mídias não vão. De um áudio, envie a transcrição.

| Estado        | O que quer dizer                                                   |
| ------------- | ------------------------------------------------------------------ |
| Na fila       | espera a vez, ou uma nova tentativa                                |
| Enviando      | o Google está recebendo e lendo o arquivo                          |
| Pronto        | já responde a perguntas                                            |
| Desatualizado | o arquivo mudou aqui depois do envio; `resend` manda a versão nova |
| Falhou        | o motivo e o que fazer aparecem ao lado                            |

Ao reenviar, a versão antiga continua respondendo até a nova ficar pronta.

## Perguntar

```bash
agentfy consult --space <space-id> "Quanto custa o croissant?"
agentfy consult --space <space-id> "Qual é o prazo?" --tag contratos --passages-only
```

`--passages-only` mostra só os trechos. `--tag` e `--source` limitam onde procurar.
Confira a fonte antes de usar uma resposta importante: ela é escrita por IA e pode
errar.

Com o Acervo ligado (ou quando o espaço tem itens guardados no Conhecimento), os
agentes recebem duas linhas no começo do trabalho que ensinam a consultar. Sem Acervo
e sem itens no Conhecimento, nada entra no pedido.

`agentfy consult` é o comando para usar sempre. Num espaço sem Acervo, ele usa a busca
local no Conhecimento desta máquina (`from: "local"`). Se o espaço ainda não tiver
nenhum item guardado no Conhecimento, ele responde com lista vazia e o aviso de que
ainda não há nada guardado. `agentfy acervo ask` pergunta só ao Acervo.

## Custo e limite

O Google cobra pela leitura dos arquivos no envio e por pergunta. Os valores estão na
[tabela de preços da API](https://ai.google.dev/gemini-api/docs/pricing). O Agentfy
registra cada pergunta por 90 dias, com quem fez, por onde e o custo estimado:

```bash
agentfy acervo questions <space-id> --limit 50 --q "croissant" --json
agentfy acervo questions show <question-id> --json
agentfy acervo set <space-id> --daily-limit 50
```

O texto da resposta e as fontes citadas ficam guardados no banco local para
consulta posterior e nunca vão para os registros do servidor. O limite conta as
últimas 24 horas e começa em 100 perguntas por espaço. Zero deixa sem limite.

## Ver e apagar o que está no Google

Quem administra vê a conta inteira, também o que outro programa criou:

```bash
agentfy acervo docs <space-id> --limit 50 --q "contrato" --source upload --state ready --sort size --order desc --json
agentfy acervo docs --all --limit 50 --json
agentfy acervo docs <space-id> --csv > acervo.csv
agentfy acervo docs resend <id-1> <id-2> --json
agentfy acervo docs delete <id-1> <id-2> --confirm-count 2 --json
agentfy acervo batch show <batch-id> --json
agentfy acervo batch cancel <batch-id>
agentfy acervo docs --all --refresh --json
agentfy acervo stores list
agentfy acervo stores docs <identificador> --limit 50 --q "externo" --json
```

A coluna que começa com `fileSearchStores/` é o **Identificador no Google**.

- A lista de documentos de um espaço (`agentfy acervo docs <space-id>`) une tudo
  o que está no repositório do espaço na cópia local do Google (incluindo itens
  **De fora**, que outro programa enviou) com os registros locais ainda na fila,
  enviando ou com falha; `--all` devolve a união de todos os repositórios da conta.
- `--csv` exporta todas as linhas filtradas, sem limite de página, com as colunas
  fixas e uma coluna para cada chave de metadado personalizado, sem nunca incluir
  chaves ou segredos. Uma célula que começa com `=`, `+`, `-`, `@`, tabulação ou
  quebra de linha ganha um `'` na frente, para a planilha não ler o texto como
  fórmula. Se a exportação parar no meio, a última linha diz **LISTA INCOMPLETA**: exporte
  de novo.
- As listas de documentos, repositórios e perguntas paginam, filtram (busca sem
  diferenciar acento nem maiúscula) e ordenam no servidor, a partir da tabela
  local e da cópia de leitura. A cópia só muda na conferência, na primeira vez que
  um repositório é aberto e com `--refresh`, que lê o Google outra vez. Se essa
  leitura falhar, a lista mostra a cópia anterior, e o campo `copy` do `--json` traz
  `state: "failed"`, o motivo e a data da última leitura que deu certo.
- A lista de repositórios é lida do Google no máximo uma vez por minuto. Criar,
  apagar, adotar ou conferir um repositório faz a lista ser lida de novo.
- Os documentos de fora, os ignorados, o `--refresh` e o apagar em lote são só para
  dono e administrador. Um membro vê e apaga, um por vez, o que é dos espaços dele.
- `agentfy acervo delete <document-id>` apaga um arquivo no Google. O original fica.
  Para apagar vários de uma vez, `agentfy acervo docs delete` exige `--confirm-count`
  igual à quantidade informada.
- `docs resend` e `docs delete` aceitam até 2.000 documentos por vez, também na web e
  no MCP. O servidor trabalha no lote em segundo plano: ele continua se a página
  fechar ou o Agentfy reiniciar, e espera sozinho quando o Google pede para ir mais
  devagar. `agentfy acervo batch show` mostra quantos foram feitos, quantos falharam
  e o motivo de cada um; `batch cancel` para o que falta e mantém o que já foi feito.
  O resultado fica guardado por 7 dias.
- Pelo MCP por HTTP, um agente vê só os documentos do espaço que informar. A lista da
  conta inteira, o `refresh` e o apagar por identificador do Google só funcionam no
  computador do Agentfy.
- `agentfy acervo reconcile <space-id>` acerta a lista com o que existe lá,
  atualiza a cópia de leitura dos itens de fora e grava data, autor e resumo da
  última conferência no servidor.
- `agentfy acervo stores adopt` traz para um espaço um repositório de fora, e `ignore`
  tira da lista o que não interessa.
- `agentfy acervo stores delete <identificador> --confirm "<nome>"` apaga o
  repositório com tudo dentro. Não dá para desfazer.

Desligar o Acervo ou remover a chave **não apaga** os arquivos no Google. Para tirar
tudo de lá, apague o repositório antes de remover a chave.

## Na interface web

O Acervo tem página própria em **`/acervo`** (e **`/acervo/<id-do-espaco>`**), com
o item **Acervo** no menu lateral no grupo **O que foi produzido**, logo depois de
**Conhecimento**, visível nos dois modos (Fácil e Avançado) para dono e
administrador. Quem tem papel de membro não vê o item no menu e recebe aviso de
acesso restrito ao abrir o endereço diretamente.

No alto da página, a faixa de estado mostra em uma linha só a situação da chave,
se o Acervo do espaço está ligado, quantos documentos existem, quanto espaço
ocupam, quando foi a última conferência e alertas clicáveis quando há arquivos com
falha ou desatualizados, junto dos botões **Enviar arquivos**, **Conferir com o
Google** e **Ajuda** (que abre as dúvidas comuns num painel lateral).

### Como cada número é contado

O alto da página e a linha do repositório usam a mesma resposta do servidor, para
que os totais sempre concordem (`prontos + enviando + com falha = documentos`).
Quando a cópia local diverge do total informado pelo Google, a tela mantém os
números do Agentfy e exibe o aviso **Conferido há X; confira com o Google para
atualizar**.

- **Documentos**: total de itens na visão escolhida (repositório do espaço,
  repositório de fora ou **Todos os documentos**), unindo os registros do Agentfy
  com os documentos de fora presentes na cópia local do Google.
- **Prontos**: documentos já disponíveis para pesquisa no Google, incluindo os que
  tiveram o arquivo local alterado depois do envio. O filtro **Pronto** segue a mesma
  regra. **Desatualizado** mostra só os alterados, que entram nas duas contagens.
- **Itens ignorados**: ficam fora da lista e de todas as contagens, também da contagem do
  repositório, até você pedir para ver os ignorados.
- **Quanto ocupa**: o total da conta é a soma de todos os espaços mais o que é de fora,
  então nunca fica menor que o de um espaço. Se o total da conta chegar menor que
  o do espaço, a tela mostra só o do espaço.
- **Enviando**: documentos que ainda não terminaram de subir para o Google,
  somando os que estão na fila e os que estão em envio.
- **Com falha**: documentos cujo envio ou leitura no Google falhou e que exigem
  nova tentativa ou remoção.

A página é dividida em três abas (`?tab=`):

- **Documentos (`?tab=documents`, abre aqui quando há chave)**: funciona como um
  gerenciador de arquivos em largura total. Com dois ou mais repositórios (ou com
  repositórios **De fora**), a coluna esquerda lista todos os repositórios da conta
  destacando o nome do espaço, com ações para ver detalhes, adotar, ignorar e
  apagar; com apenas um repositório e nada de fora, a coluna esquerda se oculta e a
  tabela ocupa toda a largura. No centro, a lista densa traz linha de resumo do
  repositório escolhido (com **Identificador no Google** copiável no Modo Avançado
  e sempre disponível no painel de detalhe; oculto na faixa no Modo Fácil), faixa
  clicável do
  resultado de **Conferir com o Google**, busca pelo nome, filtros em linha por
  origem e estado com contagem, ordenação por coluna, **Mostrar colunas** (incluindo
  cada metadado personalizado), **Baixar a lista** em CSV com todos os metadados,
  seleção múltipla com confirmações proporcionais para apagar, barra de
  acompanhamento em segundo plano (mostra feitos, falhas e total, oferece
  **Cancelar**, avisa quando o Google pede uma pausa com o horário de volta,
  continua visível se você recarregar a página no meio, limpa a seleção assim que
  a ação começa e lista cada falha com o motivo no fim), botão **Atualizar** para
  reler a lista do Google sob demanda (disponível só para quem administra), avisos
  quando a lista do Google ainda não foi lida ou falhou na última atualização (com
  data e botão **Tentar de novo**), paginação e envio por arrastar e soltar com
  fila visível numa bandeja fixa no canto inferior (que segue aberta ao trocar de
  aba). Clicar numa linha abre o painel da
  direita com todos os metadados nos dois modos (primeiro os dados locais, depois
  os dados no Google e por fim todos os metadados personalizados), cada valor
  copiável e botão **Copiar tudo**, além do link para o documento companheiro quando
  um item de Conhecimento tem conteúdo principal e original.
- **Perguntas (`?tab=questions`)**: traz a caixa **Perguntar ao acervo** no alto e,
  abaixo, o histórico pesquisável e paginado de quem perguntou o quê, quando,
  quantas fontes e o custo estimado. Clicar numa linha abre à direita o detalhe com
  a resposta e as fontes clicáveis que levam direto ao documento na aba
  **Documentos**.
- **Configuração (`?tab=settings`, abre aqui na primeira vez sem chave)**: reúne em
  blocos separados **Chave do Google** (estado, origem da chave, campo de senha que
  nunca revela o valor, guardar/trocar, **Testar chave**, **Remover chave** com
  confirmação e os três passos de "Onde consigo a chave?"), **Acervo deste espaço**
  (ligar/desligar, aviso de privacidade com aceite, **Manter o Conhecimento deste
  espaço no Acervo**, modelo e limite diário), **Quanto ocupa** (com a nota de que o
  Google conta perto de três vezes o tamanho original) e **Todos os espaços**. No
  Modo Fácil a chave vale para todos os espaços e a tela não mostra a origem da
  chave, **Onde guardar esta chave**, **Modelo das respostas** nem **Limite de
  perguntas em 24 horas**: essas escolhas ficam no Modo Avançado. No painel de um
  documento, o código que confere o conteúdo se chama
  **Código de conferência do arquivo**. Quando vários documentos mudam em seguida, a lista da aba aberta
  recarrega no máximo uma vez por segundo, e só com a página à vista. O aviso
  temporário fica ancorado no topo e reserva o próprio espaço, empurrando o
  conteúdo para baixo para nunca cobrir a última linha das tabelas nem botões. Sem
  chave, exibe uma prévia apagada da tabela indicando que os arquivos aparecerão ali
  assim que a chave for guardada.

Na página **Conhecimento** (`/knowledge`), continuam as abas **Itens** (com estado
no Acervo e ações por item quando ligado, além da opção pré-marcada **Apagar
também do acervo**) e **Perguntar** (que funciona com ou sem Acervo). Links
**Abrir o Acervo** levam diretamente a `/acervo`, e endereços antigos
`/knowledge?tab=manage` redirecionam automaticamente para `/acervo`. Em
**Configurações › Credenciais** (`/admin/credentials`), uma linha **Chave do Google
(Acervo)** também aponta para `/acervo`. Quando o espaço tem Acervo ligado, a ação
**Enviar ao acervo** segue disponível em **Arquivos**, em **Mídias** do tipo
documento e no visualizador de **Artefatos**.

## Quando algo dá errado

| O que aparece            | O que fazer                                                    |
| ------------------------ | -------------------------------------------------------------- |
| A chave não foi aceita   | copie de novo; uma chave nova pode levar um minuto para valer  |
| Limite de uso do Google  | espere alguns minutos; o envio é tentado de novo sozinho       |
| A chave é de outra conta | confirme com `--other-account` e envie os arquivos de novo     |
| O repositório sumiu      | rode `reconcile`, ligue o Acervo de novo e reenvie os arquivos |
| O arquivo não foi aceito | converta para PDF, Markdown ou texto                           |

Todos os comandos estão em [Comandos](comandos.md).
