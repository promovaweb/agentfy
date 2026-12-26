# Ligar o Gmail, a agenda e outras ferramentas

Os agentes da área **Integrações** trabalham dentro das ferramentas que você já usa:
Gmail, Google Agenda, Planilhas, Notion, Instagram e outras. Para isso, eles passam
pelo [Composio](https://composio.dev), um serviço de outra empresa que faz a ponte
entre a IA e essas ferramentas.

Você liga o Composio uma vez. Depois autoriza cada ferramenta no navegador, na página
da própria ferramenta, sem passar a sua senha ao agente.

## Antes de começar

Você precisa de:

- uma conta no Composio. Há um plano gratuito, com limites. Veja os valores de hoje na
  [página de preços](https://composio.dev/pricing);
- ser dono ou administrador no Agentfy, porque só eles mudam as conexões;
- o Claude Code instalado no computador onde o Agentfy roda, que é o programa de IA
  usado pelos agentes deste guia.

> **O que passa pelo Composio.** Quando você autoriza uma ferramenta, o Composio guarda
> essa autorização, e os dados que o agente lê ou envia passam por ele. Autorize só o
> que vai usar e, se atende clientes, confira se pode fazer isso com os dados deles.

## 1. Ligue o Composio ao Agentfy

1. Para ligar em todos os espaços, abra **Configurações › Conexões**. Se preferir ligar
   só para um cliente, clique na engrenagem ao lado do espaço no alto da tela e abra
   **Conexões** no menu lateral do espaço.
2. Abra a aba **Acrescentar**.
3. Na lista de sugestões prontas, clique em **Ligar Composio**.
4. Clique em **Aplicar agora**.

O Composio já vem pronto com o endereço `https://connect.composio.dev/mcp` e sem
chave: a entrada na sua conta é feita pelo navegador, no próximo passo. Se quiser
escolher em quais programas de IA ele fica ligado, abra o item **Composio** na aba
de conexões ligadas e deixe o Claude Code ativado.

Se você cuida de vários clientes, prefira ligar em um espaço só. Assim os agentes dos
outros espaços não alcançam essas contas.

## 2. Entre na sua conta

Este passo é feito uma vez, no computador onde o Agentfy roda e com o mesmo usuário
dele. Abra um terminal e rode:

```bash
claude mcp login composio
```

O navegador abre a página do Composio. Entre na sua conta e autorize.

Se o Agentfy roda em um servidor sem navegador, use:

```bash
claude mcp login composio --no-browser
```

O comando mostra um endereço. Abra-o no seu computador, autorize e cole de volta no
terminal o endereço para onde o navegador foi levado.

Se a conexão foi feita em um espaço só, rode o comando dentro da pasta desse espaço. O
Claude Code pode pedir para você aprovar a conexão na primeira vez.

## 3. Contrate um agente de integração

1. Abra **Agentes**, no grupo Equipe do menu, e clique em **Contratar agente**.
2. Escolha **Catálogo de agentes** e filtre pela área **Integrações**.
3. Comece pelo **Conector**. Ele mostra o que está ligado e atende a qualquer
   ferramenta. Os outros são especialistas.

| Agente | Trabalha com |
| --- | --- |
| Conector | qualquer ferramenta que você autorizou |
| Assistente de Gmail | e-mails e rascunhos |
| Assistente de agenda | Google Agenda e Calendly |
| Assistente de Google Planilhas | planilhas do Google |
| Assistente de Drive e Documentos | Google Drive e Google Documentos |
| Assistente de Notion | páginas e listas do Notion |
| Assistente de Slack | canais e recados do Slack |
| Assistente de Trello, ClickUp e Asana | quadros e tarefas |
| Assistente de HubSpot | contatos e negócios |
| Publicador de Instagram e Facebook | publicações, comentários e números |
| Publicador de LinkedIn | publicações no perfil ou na página |
| Assistente de canal do YouTube | números, comentários e textos dos vídeos |
| Assistente de loja Shopify | pedidos, produtos e estoque |
| Leitor de pagamentos do Stripe | pagamentos, só para consulta |
| Assistente de Mailchimp | campanhas de e-mail |
| Assistente de WhatsApp Business | mensagens da conta empresarial |

## 4. Autorize a primeira ferramenta

Abra a página do Conector, clique em **Conversar** e peça:

> Quero ligar o meu Gmail.

Ele responde com um endereço. Abra, entre na sua conta do Google e autorize. Volte para
a conversa e diga que terminou. Depois teste com algo que só lê:

> Quais e-mails chegaram hoje?

O endereço vale por pouco tempo. Se vencer, peça outro.

## O que o agente pergunta antes de fazer

As fichas mandam o agente mostrar o que vai fazer e esperar o seu aceite antes de
enviar, publicar, apagar ou mudar algo. O Leitor de pagamentos do Stripe só consulta.

Essa regra é uma orientação que o agente segue, e não uma trava. Por isso:

- autorize a ferramenta com o menor acesso que ela oferecer;
- comece por pedidos que só leem;
- leia a prévia antes de aceitar: conta, destinatário, texto e valor;
- se tiver duas contas da mesma ferramenta, diga qual usar no pedido.

## Usar com um assistente

Um [assistente](jeitos-de-trabalhar.md#assistentes) olha de tempos em tempos e avisa.
Ele combina com pedidos como "me avise quando um cliente escrever" ou "me conte dos
pedidos sem envio". Deixe a verificação em só avisar, e não agir sozinho, enquanto você
conhece o jeito dele.

## Cuidados de cada ferramenta

- **Instagram:** só funciona com conta comercial ou de criador. Responder comentários
  pode falhar, por uma permissão que depende da Meta. Nesse caso, o agente entrega o
  texto para você copiar.
- **WhatsApp:** precisa de uma conta empresarial cadastrada na Meta. Conta pessoal não
  serve. Fora das 24 horas depois da última mensagem do cliente, só vão modelos já
  aprovados.
- **Shopify:** a ligação pede um cadastro técnico na loja. Conte com a ajuda de quem
  cuida do seu site.
- **Notion:** o agente só vê as páginas que você marcou ao autorizar.
- **Slack:** em algumas empresas, um administrador do Slack precisa aprovar.
- **Mailchimp:** alguns recursos pedem um plano pago do Mailchimp.

## Se não funcionar

| O que aparece | O que fazer |
| --- | --- |
| O agente diz que o Composio não está ligado | Veja em **Configurações › Conexões** se há mudanças esperando e clique em **Aplicar agora** |
| A conexão está ligada, mas o agente não a encontra | Rode de novo `claude mcp login composio` e comece uma conversa nova |
| O endereço de autorização venceu | Peça outro ao agente |
| Uma ferramenta parou de responder | Peça ao Conector para verificar a ligação dela e autorize outra vez |

## Desligar

- **Uma ferramenta:** peça ao Conector para desligá-la ou, na sua conta do Composio,
  abra **Apps**, escolha a ferramenta e use **Disconnect**.
- **Tudo:** em **Configurações › Conexões**, abra o Composio, clique em **Desligar** e
  depois em **Aplicar agora**. As autorizações continuam guardadas no Composio até você
  removê-las lá.

## Pelo terminal

Os passos 1 e 2 em comandos, para quem prefere:

```bash
agentfy mcp-config add --global --name composio --title Composio --kind remote --url https://connect.composio.dev/mcp --cli claude-code
agentfy mcp-config apply --global
claude mcp login composio
```

Para ligar em um espaço só, troque `--global` por `--space <id>`. O código do espaço
aparece em `agentfy spaces list`.

Se você trocar o agente para outro programa de IA, acrescente esse programa à conexão e
entre na conta por ele: `codex mcp login composio` no Codex e
`opencode mcp auth composio` no OpenCode.
