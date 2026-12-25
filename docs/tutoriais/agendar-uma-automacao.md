# Agendar uma automação que roda toda semana

Trabalhos que se repetem toda semana, como um fechamento de caixa ou um
resumo de vendas, não precisam ser pedidos na mão toda segunda-feira.
Uma **Automação** agendada roda sozinha no dia e na hora que você
marcar, enquanto o Agentfy estiver ligado. No fim destes passos, você
terá uma automação semanal salva e visível no **Calendário**.

O exemplo usa uma padaria que quer receber toda segunda-feira às 8h um
resumo das vendas da semana anterior.

## Antes de começar

- Tenha um espaço selecionado no alto da tela.
- O computador ou servidor onde o Agentfy roda precisa estar ligado no
  horário marcado. Se quiser que ele suba sozinho, veja
  [Deixar sempre ligado](../install.md).

## Passo a passo

1. No alto do menu lateral, clique em **Novo** e escolha
   **Automação**. Você também pode abrir **Automações** e clicar em
   **Nova automação**.

2. No primeiro passo (**O pedido**), escreva o trabalho que precisa ser
   feito. Por exemplo:

   ```text
   Leia as planilhas de vendas da última semana na pasta do espaço.
   Entregue um resumo com os cinco produtos mais vendidos, o total
   da semana e três sugestões para a próxima semana.
   ```

3. Se quiser receber uma página pronta para abrir e mostrar, ligue
   **Entregar um artefato** em **Como você quer receber?** e escolha o
   formato, como **Relatório**. Depois clique em **Continuar**.

4. No passo **Quando** (ou **Quem e quando**, no **Modo Avançado**),
   selecione **Agendar ou repetir**.

5. Em **Repetição**, escolha **Dias da semana**. Marque apenas
   **Segunda** (ou o dia que preferir) e defina **Horário** como `08:00`.

   <!-- imagem: bloco de agendamento com Dias da semana marcado e Próximas execuções visível -->

6. Em **A cada vez**, escolha como organizar as entregas:
   - **Criar uma automação nova:** nasce uma automação com a data no
     título a cada semana. É a melhor escolha para relatórios.
   - **Acumular na mesma automação:** todas as semanas ficam no
     histórico da mesma automação.

7. Confira a lista **Próximas execuções** para ter certeza de que o dia
   e o horário estão corretos. Clique em **Continuar**.

8. No **Modo Avançado**, aparece também o passo **Organizar**. Acrescente
   etiquetas se quiser (por exemplo `vendas` e `semanal`) e clique em
   **Continuar**.

9. No passo **Conferir**, revise o resumo e clique em
   **Criar automação**.

10. Abra **Calendário** no menu lateral para ver a automação marcada
    nas próximas segundas-feiras.

<!-- imagem: tela Calendário mostrando a automação semanal com a marca de repetição -->

## Deu certo quando

- A automação aparece em **Automações** com o estado **Agendada** e a
  marca **Repete**.
- O **Calendário** mostra as próximas ocorrências no dia e horário
  escolhidos.
- Se quiser testar antes da data, abra a automação e clique em
  **Rodar agora**.

## Se não funcionou

- **O horário marcado passou e a automação não rodou:** abra a página da
  automação para ler o aviso. Os motivos mais comuns são o computador
  desligado na hora, o Herdr parado ou uma pergunta aberta esperando
  resposta da rodada anterior.
- **Preciso mudar o dia ou pausar nas férias:** no **Calendário**,
  arraste a automação para outro dia e escolha **Só esta vez** ou
  **Esta e as próximas**. Para pausar sem apagar, abra a automação
  e desligue **Repetição ligada** no bloco **Agendamento**.
- **O fuso horário parece diferente do meu:** vale o fuso do
  computador em que a automação foi criada. Se ele for diferente do seu,
  a página da automação mostra o nome do fuso no bloco **Agendamento**.

## Próximo passo

- [Revisar o que a IA fez](revisar-o-que-a-ia-fez.md) para conferir a
  entrega quando a automação terminar.
- [Acompanhar o uso](acompanhar-o-uso.md) para ver o histórico de
  execuções no Calendário e na Folha de ponto.
