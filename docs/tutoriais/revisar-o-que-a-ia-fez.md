# Revisar o que a IA fez, pedir ajustes e concluir

Quando um agente termina uma automação, o Agentfy não dá o trabalho por
encerrado sozinho. A automação entra em **Para revisar**, esperando o
seu olhar. Só uma pessoa conclui. No fim destes passos, você saberá
encontrar o que espera revisão, pedir um ajuste sem começar do zero e
marcar a entrega como concluída.

O exemplo usa uma padaria conferindo o relatório semanal de vendas que
um agente acabou de entregar.

## Antes de começar

- Tenha pelo menos uma automação concluída pelo agente e parada em
  **Para revisar**. Se ainda não tiver, rode uma seguindo
  [Criar um artefato](criar-um-artefato.md) ou
  [Agendar uma automação](agendar-uma-automacao.md).

## Passo a passo

1. Encontre o que está esperando você por um destes três caminhos:
   - No sino no alto da tela, na seção **Para revisar**, clicando em
     **Revisar**.
   - Na **Visão Geral**, no bloco **Precisam de você**.
   - Em **Automações**, na coluna **Para revisar** do quadro (ou usando
     o recorte rápido **Precisam de mim**).

   <!-- imagem: quadro de Automações com um cartão na coluna Para revisar -->

2. Abra a automação. No alto da página, aparece o aviso **O agente
   terminou e espera a sua revisão.**

3. Leia a resposta na conversa, abra os arquivos gerados ou confira o
   artefato entregue.

4. Se algo precisar mudar, clique em **Pedir ajuste** (também disponível
   no cartão do quadro).

5. Na janela **Pedir ajuste**, escreva exatamente o que precisa mudar no
   campo **O que falta?**. Por exemplo:

   ```text
   O total de vendas de sábado está faltando os pedidos do balcão.
   Refaça o resumo incluindo a planilha balcao-sabado.csv.
   ```

6. Clique em **Enviar ajuste**. A automação volta para **Em execução**
   enquanto o agente corrige o trabalho.

   <!-- imagem: janela Pedir ajuste com o campo O que falta? preenchido -->

7. Quando o agente terminar o ajuste, a automação volta para
   **Para revisar**. Confira novamente o resultado.

8. Estando tudo certo, clique em **Concluir**. Se a automação tiver
   repetição semanal, clicar em **Concluir** marca esta rodada como
   revisada e mantém as próximas rodadas agendadas.

## Deu certo quando

- A automação sai de **Para revisar** e aparece na coluna **Concluída**
  em **Automações**. Se ela tiver repetição ligada, volta para
  **Agendada**, à espera da próxima rodada.
- O aviso some do sino no alto da tela e do bloco **Precisam de você**
  na **Visão Geral**.

## Se não funcionou

- **Concluí por engano e preciso mexer de novo:** abra a automação,
  clique em **Mover para…** e escolha **A fazer** (para voltar a ficar
  parada) ou use **Rodar de novo** para iniciar outra execução.
- **Tentei arrastar um cartão direto para Para revisar:** só o agente
  coloca uma automação em **Para revisar** ao terminar uma rodada. Se
  quiser rodar ou ajustar, abra a automação.
- **Vi outro bloco chamado "Para revisar" em Conhecimento:** aquele
  bloco guarda rascunhos criados com **Guardar como conhecimento**, não
  entregas de automação. Veja
  [Guardar conhecimento](guardar-conhecimento.md).

## Próximo passo

- [Guardar conhecimento](guardar-conhecimento.md) se a entrega trouxe
  uma decisão ou regra que vale guardar para os próximos trabalhos.
- [Acompanhar o uso](acompanhar-o-uso.md) para conferir quanto tempo o
  agente levou e quantas automações foram concluídas.
