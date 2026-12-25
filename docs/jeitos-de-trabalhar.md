# Jeitos de trabalhar

O Agentfy tem quatro jeitos de trabalhar com a IA. Eles vão do mais livre ao mais
automático: **Chat**, **Projetos**, **Assistentes** e **Automações**. No menu, os
quatro ficam juntos, nessa ordem, no grupo "Jeitos de trabalhar".

Este guia mostra o que é cada um, quando usar e onde ficam os arquivos. Os
exemplos usam uma padaria, com um espaço chamado `padaria`.

| Jeito       | Em uma frase                            | Quem começa o trabalho            |
| ----------- | --------------------------------------- | --------------------------------- |
| Chat        | uma conversa livre com a IA             | você, a cada mensagem             |
| Projetos    | um lugar para um assunto que dura       | você, dentro do projeto           |
| Assistentes | uma IA que fica de olho em algo e avisa | o assistente, de tempos em tempos |
| Automações  | um trabalho com começo, meio e fim      | você, na hora ou com hora marcada |

## Criar pelo botão "Novo"

O botão "Novo", no alto do menu, abre uma lista com os quatro jeitos. A conversa
vem primeiro, porque é o jeito mais simples de começar. Cada opção tem uma frase
que diz para que serve.

- **Conversa** abre a caixa de uma conversa nova no Chat.
- **Projeto** abre a tela de Projetos com o painel de criar já aberto.
- **Assistente** abre a tela de Assistentes com o painel de criar já aberto.
- **Automação** abre o formulário de uma automação nova.

No teclado, Ctrl + K abre a mesma lista de qualquer tela. No Mac, use Cmd + K. A
barra `/` faz o mesmo quando você não está escrevendo em um campo.

A caixa de pedido da Visão Geral também cria uma conversa. Se você escolher um
formato de resultado, como relatório ou apresentação, o pedido vira uma
automação, porque passa a ter uma entrega. O link "Criar automação", na mesma
caixa, leva o texto para o formulário completo.

## Chat

O Chat é uma conversa livre com a IA, como em um aplicativo de mensagens. Você
escreve, a IA responde, você continua. A conversa fica guardada e pode ser
retomada depois.

**Quando usar:** para tirar uma dúvida, pensar junto, pedir um texto curto ou
testar uma ideia antes de transformar em algo maior.

- **Onde fica:** cada conversa tem uma pasta em `chats/`, dentro do espaço, com a
  data e um nome curto. O arquivo `historico.md` guarda o que foi dito.
- **Como começar:** "Novo" e depois "Conversa", ou a caixa de pedido da Visão
  Geral.
- **Com um agente:** na página de um agente, o botão "Conversar" abre uma conversa
  nova com ele já escolhido. A IA passa a seguir a ficha dele.
- **Quando crescer:** uma conversa parada pode ser levada para um projeto do mesmo
  espaço. Ela também pode virar uma automação.

## Projetos

Um projeto junta o que pertence a um mesmo assunto: as conversas, os arquivos, os
agentes e as automações. Ele tem uma memória, um texto que você e a IA mantêm com
o que já foi combinado. Toda conversa do projeto começa sabendo o que está ali.

**Quando usar:** quando o trabalho volta várias vezes ao mesmo cliente, à mesma
campanha ou ao mesmo tema, e você não quer explicar tudo de novo a cada conversa.

- **Onde fica:** cada projeto tem uma pasta em `projetos/`, dentro do espaço. Nela
  ficam o arquivo `contexto.md`, com a memória, a pasta `arquivos/` e a pasta
  `conversas/`.
- **Como começar:** "Novo" e depois "Projeto". Só o nome é obrigatório.
- **Espaço ou projeto:** o espaço é a pasta do cliente ou da empresa. O projeto é
  um assunto dentro dela. Uma padaria pode ser o espaço, com um projeto para o
  cardápio de verão e outro para a reforma da loja.

## Assistentes

Um assistente fica de olho em algo por você. Ele acorda sozinho de tempos em
tempos, faz as verificações que você descreveu e avisa quando há novidade. Cada
verificação diz se ele só avisa ou se pode agir sozinho.

**Quando usar:** para acompanhar algo que muda sem você pedir, como o estoque, os
pedidos atrasados ou uma pasta de documentos que recebe arquivos novos.

- **Onde fica:** cada assistente tem uma pasta em `assistentes/`, dentro do
  espaço. Nela ficam o arquivo `memoria.md`, com o que ele aprendeu, e a pasta
  `arquivos/`.
- **Como começar:** "Novo" e depois "Assistente". Diga o que ele acompanha e de
  quanto em quanto tempo acorda.
- **Conversar com ele:** cada assistente tem uma conversa só, que não acaba. É
  nela que ele conta as novidades e que você muda o que ele faz.
- **Na Visão Geral:** o bloco "Assistentes" mostra quando cada um acorda de novo.

## Automações

Uma automação é um trabalho com começo, meio e fim. Você descreve o que quer, um
agente faz e entrega. Ela pode rodar na hora, em uma data marcada ou se repetir.
Pode ter etapas e mais de um agente.

**Quando usar:** para o que tem uma entrega, como um relatório ou uma planilha, e
para o que se repete, como o fechamento do caixa de toda sexta-feira.

- **Onde fica:** cada automação tem uma pasta em `tarefas/`, dentro do espaço, com
  a data e o título. A pasta guarda o que o agente fez.
- **Como começar:** "Novo" e depois "Automação". Na Visão Geral, o link "Criar
  automação" leva o que você já escreveu.
- **Acompanhar:** a tela Automações tem um quadro com o que está parado, rodando,
  esperando você ou concluído. O Calendário mostra as que têm hora marcada.

## Qual escolher

Na dúvida, comece pelo Chat. É o jeito que pede menos preparo, e uma conversa
pode virar projeto ou automação depois.

| Se você quer                                            | Use         |
| ------------------------------------------------------- | ----------- |
| perguntar algo ou pensar junto                          | Chat        |
| voltar ao mesmo assunto sem explicar tudo de novo       | Projetos    |
| ser avisado quando algo mudar                           | Assistentes |
| receber uma entrega pronta                              | Automações  |
| repetir o mesmo trabalho toda semana                    | Automações  |

## Os agentes em cada jeito

Os agentes são a sua equipe. Cada um tem uma ficha, com o cargo, as regras e o
jeito de trabalhar. Eles ficam no item "Agentes" do menu.

A página de um agente tem quatro abas: Ficha, Automações, Projetos e
Assistentes. As três últimas mostram onde ele trabalha, com um link para cada
lugar.

- No **Chat**, escolha o agente ao começar a conversa, ou use "Conversar" na
  página dele.
- Em um **projeto**, inclua os agentes que cuidam daquele assunto. As conversas do
  projeto podem chamar por eles.
- Um **assistente** pode usar a ficha de um agente para seguir as mesmas regras.
| - Em uma **automação**, o agente é quem faz o trabalho. |

## O que foi produzido

O terceiro grupo do menu reúne o que o trabalho deixou, venha de qual jeito vier.

- **Artefatos** são as páginas que os agentes entregam, como relatórios e
  apresentações.
- **Arquivos** mostra a pasta do espaço.
- **Aprendizados** reúne o que os trabalhos da semana ensinaram, para você
  revisar.
- **Conhecimento do espaço** é a pasta `conhecimento/`, com o material que os
  agentes devem consultar.

O guia [Onde ficam os arquivos](arquivos.md) mostra todas as pastas. O
[guia de comandos](comandos.md) traz o comando de cada jeito, para quem usa o
terminal.
