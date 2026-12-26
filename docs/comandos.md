# Guia de comandos

Tudo o que você faz no dia a dia está nas telas do Agentfy. Este guia é para quem
também quer usar o terminal: ligar o programa, criar automações por lá ou montar
rotinas.

Aqui estão os comandos mais usados, na ordem em que costumam aparecer. Para ver
todos os grupos, commands e options sem sair da documentação, abra a
[referência completa do CLI](referencia/cli/README.md). No terminal, você também
pode acrescentar `--help` a qualquer comando:

```bash
agentfy --help
agentfy automations --help
agentfy automations create --help
```

As mensagens dos comandos são em inglês.

## Antes de começar

- **`<id>` é um código.** Espaços, automações e perguntas têm um código longo, que
  aparece na primeira coluna das listas. Copie-o no lugar de `<id>`.
- **Quem está agindo.** O terminal não pede senha: age em nome do primeiro dono da
  instalação. Nos comandos que mexem nos seus dados, `--as <usuário>` age em nome
  de outra pessoa, com as permissões dela.
- **Saída para programas.** Com `--json`, o resultado sai num formato que outros
  programas conseguem ler.

## Ligar o Agentfy

```bash
agentfy serve
```

Abre o Agentfy em `http://127.0.0.1:4460` e fica ligado até você apertar `Ctrl+C`.
`--port` troca a porta. Para abrir em outros aparelhos, veja o
[guia de instalação](install.md#abrir-em-outros-aparelhos).

## Serviço

O serviço deixa o Agentfy sempre ligado, sem terminal aberto.

| Comando | O que faz |
| --- | --- |
| `agentfy service install` | instala o serviço e liga |
| `agentfy service status` | mostra se está instalado e rodando |
| `agentfy service start` | liga |
| `agentfy service stop` | para |
| `agentfy service restart` | reinicia |
| `agentfy service logs` | mostra as últimas mensagens, no Linux e no macOS |
| `agentfy service remove` | remove o serviço e guarda os seus dados |

```bash
agentfy service install --port 4470
agentfy service logs --lines 50
```

Para ver o que a instalação faria, sem mudar nada, use
`agentfy service install --dry-run`.

## Herdr

O Herdr abre os terminais onde os agentes trabalham.

```bash
agentfy herdr install
agentfy herdr start
```

O primeiro instala ou atualiza o Herdr. O segundo liga o Herdr quando ele está
parado. Os dois pedem confirmação antes.

## Espaços

Um espaço é um cliente ou projeto, com a pasta dele e as pessoas que podem usá-lo.

```bash
agentfy spaces create --name "Padaria" --path /srv/clientes/padaria
agentfy spaces list
agentfy spaces members <id> --set ana,bia
```

- `--path` pede o caminho completo da pasta. Se ela não existir, é criada.
- `--set` recebe a lista inteira de pessoas. Quem ficar de fora perde o acesso.
- `agentfy spaces archive <id>` tira o espaço de uso sem apagar a pasta.
  `agentfy spaces restore <id>` traz de volta.

## Chat, projetos e assistentes

O Agentfy tem quatro [jeitos de trabalhar](jeitos-de-trabalhar.md). Cada um tem o
seu comando. As automações estão na seção seguinte.

```bash
agentfy chat create --space <id> --message "Quanto cobrar pelo pão de queijo?"
agentfy chat list
agentfy chat send <id> --text "E no atacado?"
agentfy projects create --space <id> --name "Cardápio de verão"
agentfy projects conversations create <id> --message "Sugira três sobremesas geladas"
agentfy assistants create --space <id> --name "Vigia do estoque" --interval 60
agentfy assistants agents set <id> @marina @davi
agentfy assistants run-now <id>
```

- `chat create` abre uma conversa e já envia a primeira mensagem. `chat send`
  continua a mesma conversa.
- `projects conversations create` abre uma conversa dentro do projeto, que começa
  com a memória dele.
- `assistants create` cria um assistente que acorda a cada 60 minutos.
  `assistants run-now` faz uma rodada na hora, sem esperar.
- `assistants agents set` escolhe até 5 agentes para o assistente, em ordem. Ele usa
  o que todos ensinam e, quando dois discordam, vale o que vem antes. Para mudar um
  por vez, use `add`, `remove` e `move <id> <agente> --position 1`. Ao criar, repita
  `--agent` para cada agente.

## Automações

```bash
agentfy automations create --space <id> --text "Resuma as vendas de dezembro" --run
agentfy automations list
agentfy automations show <id>
```

O grupo `agentfy automations` também atende por `agentfy tasks`, o nome
antigo: os dois fazem a mesma coisa.

Com `--run`, o agente começa na hora. Sem ele, a automação fica parada, à espera.
Para um pedido longo, escreva o texto num arquivo e use `--text-file pedido.txt`.

| Comando                                           | O que faz                                         |
| ------------------------------------------------- | ------------------------------------------------- |
| `agentfy automations board`                       | mostra o quadro, com uma coluna por estado        |
| `agentfy automations run <id>`                    | põe o agente para trabalhar numa automação parada |
| `agentfy automations stop <id>`                   | pede ao agente que pare                           |
| `agentfy automations adjust <id> --text "..."`    | pede um ajuste no que ele entregou                |
| `agentfy automations agents set <id> --agent ...` | escolhe até 5 agentes para trabalhar juntos       |
| `agentfy automations usage <id>`                  | mostra o uso e o tempo de cada agente             |
| `agentfy automations complete <id>`               | marca como concluída                              |
| `agentfy automations reopen <id>`                 | volta uma automação concluída para parada         |
| `agentfy automations archive <id>`                | tira das listas, sem apagar                       |

Para mandar um arquivo junto com a automação:

```bash
agentfy attachments add <id-da-automação> ./vendas.xlsx
```

## Perguntas

Quando falta uma informação, o agente para e pergunta.

```bash
agentfy questions list
agentfy questions show <id>
agentfy questions answer <id> --option 1
agentfy questions answer <id> --text "Use os preços de janeiro"
```

`show` mostra a pergunta e as opções numeradas. Responda com o número ou, quando a
pergunta aceita, com um texto. `agentfy questions dismiss <id>` fecha a pergunta sem
responder. Dependendo do programa de IA, o agente para ou segue sem a resposta, e o
comando diz qual dos dois aconteceu.

## Artefatos

Um artefato é uma página com o resultado da automação: relatório, tabela,
apresentação e outros formatos.

```bash
agentfy artifacts request --task <id> --kind report --text "Vendas por semana"
agentfy artifacts list --task <id>
agentfy artifacts export <id-do-artefato> --out ./vendas.html
```

- `request` pede a página ao agente da automação. Sem `--kind`, ele escolhe o formato.
- `agentfy artifacts kinds` lista os tipos que podem ir em `--kind`. Para instalar
  outros, veja [Agentes prontos e tipos de artefato](catalogo.md).
- `export` salva um arquivo que abre em qualquer navegador, mesmo sem o Agentfy.
- `agentfy artifacts versions <id-do-artefato>` lista as versões. As antigas ficam
  guardadas.

## Equipe

São os agentes que você contrata, cada um com a sua função e o seu jeito de
trabalhar. O Claude Code, o Codex e os outros são os programas de IA que eles usam.

```bash
agentfy agents openings
agentfy agents create --opening writer --name "Marina"
agentfy automations create --space <id> --text "Escreva o post da semana" --collaborator marina --run
```

`openings` lista as vagas prontas. O código da primeira coluna vai em `--opening`.
Depois de contratar, use o nome curto do agente, como `marina`. Na automação, ele vai em
`--collaborator`.

Para contratar do catálogo na internet, use `agentfy catalog agents list` (com
`--area` aceitando qualquer uma das 20 áreas) e
`agentfy catalog agents install <área>/<nome>`. O
[guia do catálogo](catalogo.md) explica a atualização.

`agentfy agents show <id>` mostra o endereço da foto (`Avatar:`), e a saída `--json`
de `agents list` e `agents show` inclui `hasAvatar` e `avatarUrl`. `agentfy agents export`
e `agentfy agents import` levam e revalidam a foto (`avatarSvg`) na ficha portátil.

`agentfy collaborators` é o nome antigo do mesmo comando e continua funcionando.

Para ele se lembrar de algo nas próximas automações:

```bash
agentfy agents notes add marina --text "Trate o cliente por você"
```

## Agenda

Uma automação pode rodar sozinha, uma vez ou com repetição. O Agentfy precisa estar
ligado na hora marcada.

```bash
agentfy automations schedule set <id> --at "2027-01-15 08:00"
agentfy automations schedule set <id> --daily 08:00
agentfy automations schedule set <id> --weekdays mon,wed --time 08:30
agentfy automations schedule set <id> --monthly last --time 18:00
```

Os dias da semana são em inglês: `mon`, `tue`, `wed`, `thu`, `fri`, `sat` e `sun`.
`last` é o último dia do mês. O horário é o do computador onde o Agentfy roda. Para
usar outro, acrescente `--timezone America/Sao_Paulo`.

| Comando | O que faz |
| --- | --- |
| `agentfy automations schedule list` | lista o que está agendado |
| `agentfy automations schedule preview --daily 08:00` | mostra as próximas datas, sem salvar |
| `agentfy automations schedule pause <id>` | pausa uma repetição |
| `agentfy automations schedule resume <id>` | retoma |
| `agentfy automations schedule run-now <id>` | roda agora, sem esperar a hora |
| `agentfy automations schedule remove <id>` | tira da agenda |

## Habilidades

Uma habilidade ensina o agente a fazer um tipo de trabalho.

```bash
agentfy skills list --space <id>
agentfy skills install promovaweb/herdrfy --space <id>
```

O [guia de habilidades](habilidades.md) explica como escolher, atualizar e remover.

## Marca

```bash
agentfy brand set --name "Oficina Norte"
agentfy brand logo set --slot light --file ./logo.png
agentfy brand palette
agentfy brand palette blue
```

- O logo é PNG ou JPEG, com até 1 MiB. `--slot` é `light` (para fundo claro),
  `dark` (para fundo escuro) ou `icon` (o ícone, que precisa ser quadrado).
- `agentfy brand palette` sozinho lista as cores prontas.
- `agentfy brand reset` volta ao nome, ao logo e às cores originais.

## Usuários

```bash
agentfy users list
agentfy users invite --role member
agentfy users reset-link <usuário>
```

`invite` cria um convite, que vale sete dias. `reset-link` cria um link para a
pessoa escolher outra senha, que vale 24 horas. O comando mostra só o final do
link: junte-o ao endereço do seu Agentfy, como em
`http://127.0.0.1:4460/invite/<código>`. Cada link serve uma vez.

Os papéis são `owner` (dono), `admin` (administrador) e `member` (membro). Para
mudar o papel de alguém ou tirar o acesso:

```bash
agentfy users role <usuário> admin
agentfy users disable <usuário>
```

Se você esqueceu a própria senha, crie outra pelo terminal, no Linux ou no macOS.
O texto digitado não aparece na tela. Aperte Enter no fim:

```bash
read -rs SENHA && printf '%s' "$SENHA" | agentfy server user set <usuário> --stdin
```

## Atualização

```bash
agentfy update status
agentfy update check
agentfy update apply
agentfy update rollback
```

Na ordem: mostra a versão instalada, procura uma nova, instala e volta à anterior.
Os detalhes estão no [guia de instalação](install.md#atualizar).

## Diagnóstico

```bash
agentfy doctor
agentfy --version
```

`doctor` confere a pasta de dados, o espaço em disco, o Herdr e os programas de IA
instalados, sem alterar nada. Cada linha começa com `ok`, `warn` (aviso) ou `fail`
(problema a resolver). Envie esse resultado quando pedir ajuda.

## Conhecimento

Guarde uma conversa, encontre um item e escolha o que a IA recebe:

```bash
agentfy knowledge list --space <id> --query "preços"
agentfy knowledge draft <chat-id> --from chat --out precos.md
agentfy knowledge save --draft <rascunho-id> --file precos.md
agentfy knowledge link chat <chat-id> --item space:<id>/precos.md
agentfy knowledge preview chat <chat-id>
agentfy knowledge search --space <id> "cafe especial" --json
agentfy knowledge index rebuild --space <id> --json
agentfy knowledge suggest set --space <id> --on --json
agentfy knowledge about set --space <id> --kind company --name "Padaria da Ana"
agentfy knowledge about show --space <id> --json
agentfy knowledge always list --space <id> --json
```

Veja o guia completo em
[conhecimento.md](conhecimento.md).

## Mídias

Guarde e ligue logos, prints, imagens, PDFs, vídeos e áudios pelo terminal:

```bash
agentfy media list --space <id> --q "logo" --json
agentfy media add ./logo.png --space <id> --description "Logo principal" --tag logo --json
agentfy media import --source task-attachment --source-id <anexo-id> --space <id> --json
agentfy media link chat <chat-id> <media-id> --json
agentfy chat prompt-preview <chat-id> --json
```

Veja o guia completo em
[midias.md](midias.md).

## Acervo

```bash
agentfy acervo key set --stdin
agentfy acervo key test --json
agentfy acervo enable <space-id>
agentfy acervo accept-notice <space-id>
agentfy acervo set <space-id> --keep-knowledge
agentfy acervo send <space-id> --path contratos/2026.pdf
agentfy acervo docs <space-id> --limit 50 --q "contrato" --sort size --order desc --json
agentfy acervo docs --all --limit 50 --json
agentfy acervo docs <space-id> --csv > acervo.csv
agentfy acervo docs resend <id-1> <id-2> --json
agentfy acervo docs delete <id-1> <id-2> --confirm-count 2 --json
agentfy acervo batch show <batch-id> --json
agentfy acervo batch cancel <batch-id>
agentfy acervo questions <space-id> --limit 50 --q "prazo" --json
agentfy acervo questions show <question-id> --json
agentfy consult --space <space-id> "Qual é o prazo do contrato?"
```

Os arquivos enviados saem da máquina e ficam no Google. Leia o aviso em
[acervo.md](acervo.md).

## Códigos de saída

Todo comando termina com um número, útil para quem escreve scripts. Zero é sucesso.

| Código | O que aconteceu |
| --- | --- |
| 0 | deu certo |
| 1 | falha sem código próprio |
| 2 | comando ou opção escrita errado |
| 3 | instalação incompleta: pasta ou banco de dados |
| 6 | o que você pediu não existe |
| 7 | sem permissão |
| 9 | falha na ligação com outro programa de IA (`agentfy mcp`) |
| 10 | o Agentfy não conseguiu abrir, por exemplo com a porta ocupada |
| 12 | disco cheio |
| 13 | Herdr ausente, antigo ou parado |
| 75 | o servidor fechou para abrir em outra versão |
| 130 | você cancelou |
