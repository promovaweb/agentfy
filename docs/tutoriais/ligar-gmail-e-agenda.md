# Ligar o Gmail e o Google Agenda aos seus agentes

Com os agentes da área **Integrações**, a IA pode ler e-mails, preparar
rascunhos e consultar sua agenda sem você passar sua senha ao agente. A
ponte entre o Agentfy e essas ferramentas é feita pelo
[Composio](https://composio.dev). No fim destes passos, você terá o
Composio ligado, o agente **Conector** contratado e seu Gmail e Google
Agenda respondendo a consultas de leitura.

O exemplo usa um escritório de consultoria que quer consultar os e-mails
do dia e os compromissos da semana antes de começar o expediente.

> **O que passa pelo Composio:** ao autorizar o Gmail ou a agenda, a
> autorização fica no Composio e os dados lidos ou enviados passam por
> ele. Autorize só o que for usar e confira se pode fazer isso com dados
> de clientes. O Composio tem um plano gratuito com limites; confira os
> valores atuais no site do Composio.

## Antes de começar

- Você precisa ser dono ou administrador no Agentfy.
- Crie uma conta no [Composio](https://composio.dev).
- Tenha o Claude Code instalado no computador onde o Agentfy roda.
- Para detalhes completos, outras ferramentas e cuidados de cada uma,
  consulte o guia [Ligar outras ferramentas](../integracoes.md).

## Passo a passo

1. Abra **Configurações › Conexões** para começar ligando o Composio em
   todos os espaços. Se você atende vários clientes e quer manter as contas
   separadas, clique na engrenagem ao lado do nome do espaço no alto da tela
   e abra **Conexões** no menu do espaço.

2. Confira se você está no espaço certo no título da página antes de
   seguir.

3. Abra a aba **Acrescentar**, encontre a sugestão pronta **Ligar
   Composio** e clique nela.

4. Clique em **Aplicar agora** e espere a confirmação de que os arquivos
   dos programas de IA foram atualizados.

   <!-- imagem: tela Configurações › Conexões mostrando o Composio ligado -->

5. Entre na sua conta do Composio uma única vez. No computador onde o
   Agentfy roda, abra um terminal e execute:

   ```bash
   claude mcp login composio
   ```

   Se no passo 2 você escolheu um espaço só, rode o comando dentro da pasta
   desse espaço.

   O navegador abre a página do Composio para você entrar e autorizar.
   Se o Agentfy estiver num servidor sem navegador (por exemplo, um
   servidor na StayCloud), use `claude mcp login composio --no-browser`,
   abra o endereço exibido no seu computador e cole de volta no terminal
   o endereço final.

6. De volta ao Agentfy, abra **Agentes** no menu lateral e clique em
   **Contratar agente**.

7. Escolha **Catálogo de agentes**, filtre pela área **Integrações** e
   contrate o **Conector**. Se quiser agentes dedicados depois, contrate
   também o **Assistente de Gmail** e o **Assistente de agenda**.

8. Abra a página do **Conector** e clique em **Conversar**. Peça:

   ```text
   Quero ligar o meu Gmail.
   ```

9. O agente devolve um endereço de autorização. Abra esse endereço no
   navegador, entre na sua conta do Google e autorize. Volte para a
   conversa e avise que terminou.

   <!-- imagem: conversa com o Conector mostrando o pedido de ligação do Gmail e a primeira consulta -->

10. Teste com um pedido que só lê, sem alterar nada:

    ```text
    Quais e-mails chegaram hoje?
    ```

11. Repita o processo na mesma conversa para a agenda:

    ```text
    Quero ligar o meu Google Agenda.
    ```

    Autorize no navegador, avise que terminou e teste com:

    ```text
    Quais compromissos eu tenho marcados para amanhã?
    ```

## Deu certo quando

- O **Conector** lista os e-mails de hoje e os compromissos de amanhã
  sem erro.
- Antes de enviar um e-mail ou criar um evento, o agente mostra uma
  prévia (conta, destinatário, horário e texto) e pede seu aceite.

## Se não funcionou

- **O agente disse que o Composio não está ligado:** abra
  **Configurações › Conexões**, confira se há alterações pendentes e
  clique em **Aplicar agora**.
- **O agente não encontra a conexão mesmo ligada:** rode novamente
  `claude mcp login composio` e abra uma conversa nova com o agente.
- **O endereço de autorização expirou:** os endereços valem por pouco
  tempo. Peça outro ao **Conector** na própria conversa.

## Próximo passo

- [Ligar outras ferramentas](../integracoes.md) para ver os 16
  agentes de integração, desligar ferramentas e usar com outros programas de IA.
- [Criar um assistente](criar-um-assistente.md) para acompanhar novos
  e-mails ou compromissos em modo **Só avisar**.
