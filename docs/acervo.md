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

Quem administra lê e aceita este aviso uma vez por espaço. Sem o aceite, nada sai. O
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
   ```

   A chave é conferida com o Google e fica cifrada. Ela não aparece de novo em
   nenhuma tela, comando ou registro.
4. Ligue o Acervo do espaço e aceite o aviso:

   ```bash
   agentfy acervo enable <space-id>
   agentfy acervo accept-notice <space-id>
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
agentfy acervo questions <space-id>
agentfy acervo set <space-id> --daily-limit 50
```

O limite conta as últimas 24 horas e começa em 100 perguntas por espaço. Zero deixa
sem limite.

## Ver e apagar o que está no Google

Quem administra vê a conta inteira, também o que outro programa criou:

```bash
agentfy acervo docs <space-id>
agentfy acervo stores list
agentfy acervo stores docs <identificador>
```

A coluna que começa com `fileSearchStores/` é o **Identificador no Google**.

- `agentfy acervo delete <document-id>` apaga um arquivo no Google. O original fica.
- `agentfy acervo reconcile <space-id>` acerta a lista com o que existe lá.
- `agentfy acervo stores adopt` traz para um espaço um repositório de fora, e `ignore`
  tira da lista o que não interessa.
- `agentfy acervo stores delete <identificador> --confirm "<nome>"` apaga o
  repositório com tudo dentro. Não dá para desfazer.

Desligar o Acervo ou remover a chave **não apaga** os arquivos no Google. Para tirar
tudo de lá, apague o repositório antes de remover a chave.

## Na interface web

O Acervo vive dentro da página **Conhecimento** (`/knowledge`), organizado em abas
no alto (`?tab=`):

- **Itens (`?tab=items`)**: lista os itens do espaço com busca local por conteúdo e
  trecho encontrado. Quando o Acervo do espaço está ligado, cada item exibe o estado
  com ícone e palavra (`No acervo`, `Enviando`, `Na fila`, `Falhou`, `Desatualizado`
  ou `Não enviar`) e oferece **Enviar ao acervo**, **Enviar de novo**, **Não enviar**
  e **Tirar do acervo**. Ao apagar um item que está no Acervo, a confirmação traz
  marcada a opção **Apagar também do acervo** (desmarcar é escolha consciente).
- **Perguntar (`?tab=ask`)**: caixa grande com três exemplos clicáveis tirados dos
  títulos dos itens, resposta com trechos e links para abrir cada item, e histórico
  das últimas perguntas. Funciona mesmo sem Acervo (pela busca local), com uma linha
  discreta convidando dono e administrador a **Ligar o Acervo** num passo a passo em
  linguagem comum (aviso de privacidade do servidor, campo de senha com link "Onde
  consigo a chave?" e interruptor **Manter o Conhecimento deste espaço no Acervo**).
- **Gerenciar o acervo (`?tab=manage`, Modo Avançado para dono e administrador)**:
  mostra a chave em uso (sem exibir o valor) com troca e remoção, todos os
  repositórios da conta (do Agentfy e **De fora**) com **Identificador no Google**
  copiável, os documentos de cada repositório com origem, estado, tamanho, data e
  metadados, ações de reenviar, apagar documento, **Conferir com o Google** com
  resumo de divergências, adotar ou ignorar o que é de fora, apagar repositório
  digitando o nome exato, e o registro de uso com perguntas, quem perguntou e custo
  estimado. Tudo atualiza ao vivo por `acervo.changed`.
- **Envio manual fora do Conhecimento**: quando o espaço tem Acervo ligado, a ação
  **Enviar ao acervo** também aparece em **Arquivos**, em **Mídias** do tipo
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
