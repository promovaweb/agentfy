# Criar um assistente para vigiar uma rotina

Existem coisas que você precisa conferir sempre, mas só quer ser
interrompido quando houver novidade. Um **Assistente** acorda sozinho de
tempos em tempos, faz a verificação que você pediu na mesma conversa e
avisa quando encontra algo fora do comum. No fim destes passos, você
terá um assistente ativo, testado na hora e configurado para avisar você.

O exemplo usa uma padaria que guarda a lista de pedidos em aberto numa
pasta do espaço e quer ser avisada se algum pedido passar do prazo.

## Antes de começar

- Tenha um espaço selecionado no alto da tela.
- Tenha pelo menos um arquivo de teste na pasta do espaço (como uma
  lista de pedidos ou de estoque) para o assistente conferir.

## Passo a passo

1. No alto do menu lateral, clique em **Novo** e escolha
   **Assistente**. Você também pode abrir **Assistentes** no menu e
   clicar em **Novo assistente**.

2. Em **O que ele deve vigiar?**, descreva o que ele precisa olhar e
   quando avisar. Por exemplo:

   ```text
   Olhe a lista de pedidos na pasta do espaço e me avise se algum
   pedido estiver com entrega para hoje sem confirmação de preparo.
   ```

3. Em **Como ele se chama?**, dê um nome fácil de reconhecer na lista,
   como "Fiscal dos pedidos".

4. Confira o resumo **O que acontece depois** na parte de baixo. No
   **Modo Fácil**, o assistente já nasce conferindo a cada 1 hora e em
   **Só avisar**, sem mudar nada por conta própria.

5. Clique em **Criar assistente**.

   <!-- imagem: tela Novo assistente preenchida no Modo Fácil -->

6. Na página do assistente, clique em **Verificar agora**, no alto da
   tela, para testar a primeira rodada sem esperar o horário automático.

7. Acompanhe a resposta na aba **Conversa**. Cada rodada mostra o selo
   **Com novidade**, **Sem novidades** ou **Com falha**.

8. Quem cria o assistente já recebe os avisos no sino do Agentfy. Se outra
   pessoa também quiser ser avisada, ela abre o assistente e liga
   **Receber avisos** em **Mais ações do assistente**.

9. Abra a aba **Verificações** para revisar o texto da primeira
   verificação ou adicionar outra com **Nova verificação**. Confira que
   o modo está em **Só avisar**. Só mude para **Pode agir sozinho**
   depois de confiar na rotina (essa opção aparece apenas para dono e
   administrador).

10. Abra a aba **Quando acorda** se quiser mudar o intervalo automático
    (entre 5 minutos e 7 dias) e clique em **Salvar intervalo**.

<!-- imagem: página do assistente com as abas Conversa, Verificações, Agentes e Quando acorda -->

## Deu certo quando

- A aba **Conversa** mostra o resultado da verificação manual feita com
  **Verificar agora**.
- A aba **Histórico** registra a rodada e o status do assistente está
  como **Ligado**.
- A tela **Assistentes** mostra o cartão do assistente com nome, o que ele
  vigia, última novidade (quando houver), estado, frequência, próxima
  conferência e o botão de **Pausar** ou **Ligar** direto no cartão.
- O bloco **Assistentes**, na **Visão Geral**, mostra quando ele acorda
  da próxima vez.

## Como parar uma conferência

- **Enquanto o assistente está conferindo:** na página do assistente,
  clique em **Parar**, ao lado de **Conferindo agora** (que mostra há
  quanto tempo ela começou). A conferência para na hora, sem janela de
  confirmação, e o assistente continua ligado para o próximo horário.
- **Pela lista de assistentes:** no cartão do assistente que está
  conferindo, aparece **Conferindo agora** com o tempo decorrido no lugar
  da próxima conferência e um botão **Parar** direto (sem confirmação) no
  lugar de **Pausar**; a ação **Parar conferência** também fica disponível
  no menu do cartão.
- **Ao pausar:** clicar em **Pausar** no cartão ou na tela do assistente
  também para a conferência que estiver em andamento.
- **Se uma conferência travar:** se o programa de IA ficar sem responder
  por 30 minutos (configurável em `settings.toml` com
  `[assistants] run_timeout_minutes`) ou se a conversa encerrar no meio,
  o Agentfy encerra a conferência automaticamente, registra o motivo na
  conversa e no **Histórico**, avisa no sino e agenda a próxima.

## Se não funcionou

- **O assistente pausou sozinho com aviso de falhas:** depois de três
  falhas seguidas, o Agentfy pausa o assistente para não repetir erro.
  Abra a aba **Histórico**, leia o motivo da falha, corrija o problema e
  clique em **Retomar**.
- **Ele não encontrou os arquivos que deveria vigiar:** confirme em
  **Arquivos** se os documentos estão dentro da pasta do espaço ou na
  aba **Arquivos** do próprio assistente.
- **Quero que o assistente use regras de especialistas da equipe:** abra
  a aba **Agentes** do assistente e clique em **Adicionar agente** para
  escolher até cinco agentes do espaço, na ordem que vale mais.

## Próximo passo

- [Escolher e ajustar um agente](escolher-e-ajustar-um-agente.md) para
  dar especialistas ao seu assistente.
- [Agendar uma automação](agendar-uma-automacao.md) quando você quiser
  uma entrega pronta em dia e hora fixos, em vez de vigiar novidades.
