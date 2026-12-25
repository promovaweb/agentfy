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

## Todos os espaços só para ver

Se você trabalha com mais de um espaço, a opção **Todos os espaços** no seletor
do topo serve só para acompanhar tudo em um lugar, sem risco de criar ou alterar
algo no espaço errado.

- Enquanto estiver em **Todos os espaços**, uma faixa discreta no alto avisa o
  modo e deixa cada espaço a um toque.
- As listas, o quadro de automações e o calendário ficam só para ver: você pode
  filtrar, ordenar e consultar, mas não cria nem arrasta nada por ali.
- Para trabalhar em algo que apareceu na lista, basta abrir o item: o Agentfy
  entra no espaço dele automaticamente e libera tudo normalmente. Se voltar,
  você retorna para a visão de todos os espaços.
- O botão **Novo** continua disponível e pede para você escolher o espaço antes
  de começar. **Arquivos** e **Conhecimento do espaço** também pedem para
  escolher um espaço quando nenhum está selecionado.
- Áreas gerais, como **Configurações**, **Agentes** (para contratar, editar ou
  pausar) e o sino de perguntas, continuam funcionando normalmente.

## Criar pelo botão "Novo"

O botão "Novo", no alto do menu, abre uma lista com os quatro jeitos. A conversa
vem primeiro, porque é o jeito mais simples de começar. Cada opção tem uma frase
que diz para que serve.

- **Conversa** abre a caixa de uma conversa nova no Chat.
- **Projeto** abre a tela de criar um projeto.
- **Assistente** abre a tela de criar um assistente.
- **Automação** abre a tela de criar uma automação.

No teclado, Ctrl + K abre a mesma lista de qualquer tela. No Mac, use Cmd + K. A
barra `/` faz o mesmo quando você não está escrevendo em um campo.

A caixa de pedido da Visão Geral também cria uma conversa. Se você escolher um
formato de resultado, como relatório ou apresentação, o pedido vira uma
automação, porque passa a ter uma entrega. O link "Criar automação", na mesma
caixa, leva o texto para o formulário completo. A caixa traz exemplos para
tocar e diz, antes de você enviar, o que vai ser criado e em qual espaço.

## Como é criar

As quatro telas de criar têm o mesmo desenho, para você não precisar aprender
quatro vezes.

- **Uma pergunta no alto.** Em vez de um formulário cheio de campos, a tela
  pergunta o principal: "Sobre o que é este projeto?", "O que ele deve vigiar?",
  "O que você precisa que seja feito?".
- **Um exemplo para começar.** Abaixo do campo há três ou quatro exemplos de um
  negócio pequeno. Toque um e os campos são preenchidos. Depois é só ajustar.
- **Uma frase de ajuda em cada campo.** Ela diz para que o campo serve.
- **"O que acontece depois".** A última linha da tela mostra onde a coisa vai
  ficar, quem vai fazer, quando e o que você vai ver. Ela muda enquanto você
  escreve.
- **"Dúvidas comuns".** À direita ficam as perguntas que mais aparecem sobre
  aquele jeito de trabalhar. Você pode recolher a lateral. No celular, ela vira
  um bloco no fim da tela.

**O espaço.** O que você cria fica no espaço escolhido no alto da tela, e a tela
de criar mostra o nome dele. Se você estiver em "Todos os espaços", ela pergunta
antes "Em qual espaço?", e a sua escolha passa a valer no alto também.

**Modo Fácil e Modo Avançado.** No Modo Fácil a tela pede só o essencial e o
sistema decide o resto com um bom padrão. No Modo Avançado aparecem as escolhas:
qual IA responde, de quanto em quanto tempo o assistente olha, quem faz a
automação, e assim por diante. Você troca de modo no alto da tela, quando
quiser.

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
- **Como começar:** "Novo" e depois "Projeto". A tela pergunta "Sobre o que é
  este projeto?". Só o nome é obrigatório; o objetivo ajuda a equipe a lembrar
  para que ele serve.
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
- **Como começar:** "Novo" e depois "Assistente". A tela pergunta "O que ele
  deve vigiar?" e como ele se chama. No Modo Fácil ele olha a cada 1 hora, e
  você muda isso depois na página dele. No Modo Avançado você escolhe ao criar.
- **Conversar com ele:** cada assistente tem uma conversa só, que não acaba. É
  nela que ele conta as novidades e que você muda o que ele faz.
- **Com mais de um agente:** abra a aba Agentes na página do assistente para escolher até
  5 agentes do espaço, na ordem que preferir (ou já escolha na criação, no Modo Avançado).
  Ele continua trabalhando como uma pessoa só, usando o que todos sabem: um pode ensinar a
  falar com o cliente e outro a olhar os números. Quando dois discordam, vale o que vem
  primeiro na lista. No que ele pode fazer, vale sempre a regra mais cuidadosa: se um agente
  não pode apagar arquivos, o assistente também não pode.
- **Agente pausado e histórico:** um agente pausado continua na lista com um aviso, mas
  fica de fora até você reativar. No Histórico, cada rodada mostra as fotos de quem foi
  usado e marca quem foi pulado, com o motivo. Na lista de assistentes, as fotos pequenas
  mostram de relance quem participa de cada um.
- **Na Visão Geral:** o bloco "Assistentes" mostra quando cada um acorda de novo.

## Automações

Uma automação é um trabalho com começo, meio e fim. Você descreve o que quer, um
agente faz e entrega. Ela pode rodar na hora, em uma data marcada ou se repetir.
Pode ter etapas e mais de um agente.

**Quando usar:** para o que tem uma entrega, como um relatório ou uma planilha, e
para o que se repete, como o fechamento do caixa de toda sexta-feira.

- **Onde fica:** cada automação tem uma pasta em `tarefas/`, dentro do espaço, com
  a data e o título. A pasta guarda o que o agente fez.
- **Como começar:** "Novo" e depois "Automação". A tela pergunta "O que você
  precisa que seja feito?" e segue em passos curtos: o pedido, quando ela roda e
  a conferência. Na Visão Geral, o link "Criar automação" leva o que você já
  escreveu.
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
- Um **assistente** pode reunir até 5 agentes na aba Agentes, em ordem de peso.
- Em uma **automação**, o agente é quem faz o trabalho.

## O que foi produzido

O terceiro grupo do menu reúne o que o trabalho deixou, venha de qual jeito vier.

- **Artefatos** são as páginas que os agentes entregam, como relatórios e
  apresentações.
- **Arquivos** mostra a pasta do espaço.
- **Mídias** reúne logos, prints de tela, imagens, PDFs, vídeos e áudios
  prontos para reutilizar em qualquer lugar. Você pode enviar direto para lá ou
  usar **Guardar em Mídias** em um anexo de conversa, anexo de automação,
  arquivo do espaço ou artefato, e depois escolher essas mídias no Chat, em
  Projetos, Assistentes, Automações e Agentes vendo a prévia do que a IA recebe.
- **Aprendizados** (Modo Avançado) reúne o que os trabalhos da semana ensinaram,
  para você revisar. No Modo Fácil, o grupo mostra **Artefatos**, **Arquivos**,
  **Mídias** e **Conhecimento**.
- **Sobre a empresa** é o primeiro conhecimento do espaço. A Visão Geral convida
  você a contar, em dois minutos, o que a empresa faz, para quem vende e como
  fala. A IA passa a ler esse texto em todo trabalho do espaço, e você muda
  quando quiser, no alto da página Conhecimento.
- **Conhecimento** reúne o que a IA precisa saber sobre o seu trabalho, com abas
  para **Itens** (busca dentro do texto com trechos e filtros por etiqueta e
  coleção) e **Perguntar** (funciona com a busca local ou com o **Acervo** ligado no
  Google). O que está guardado no Google se administra na página **Acervo**. Em
  qualquer conversa, projeto, assistente, automação ou artefato você pode clicar em
  **Guardar como conhecimento**, revisar o rascunho preparado pela IA com barra
  simples de formatação e **Ver como fica** (ou continuar depois em **Para
  revisar**) e salvar. Para levar conhecimento, mídias ou arquivos da sua máquina
  para uma conversa, use o botão único **Anexar** (Conhecimento, Mídias e Do
  computador), e veja na prévia **O que a IA vai receber** tanto o que você
  escolheu quanto os itens marcados como **Sugerido pelo Agentfy** (no Modo
  Avançado, o interruptor **Sugerir conhecimento sozinho** permite ligar ou
  desligar essa ajuda por espaço e por trabalho).

O guia [Onde ficam os arquivos](arquivos.md) mostra todas as pastas, o
[guia de Conhecimento](conhecimento.md) explica como guardar e organizar o que a
IA consulta, o [guia de Mídias](midias.md) explica como organizar e reutilizar
suas mídias e o [guia de comandos](comandos.md) traz o comando de cada jeito,
para quem usa o terminal.
