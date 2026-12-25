# Acompanhar agendas, execuções, horas e consumo

Depois que os agentes e as automações começam a rodar toda semana, você
precisa saber o que está marcado, o que está trabalhando agora, quanto
tempo cada entrega levou e quanto ainda dá para usar da IA. O grupo
**Acompanhar**, no menu lateral, reúne quatro telas para isso. No fim
destes passos, você saberá quando abrir cada uma delas.

O exemplo usa o dono de uma agência conferindo o fechamento da semana na
sexta-feira à tarde.

## Antes de começar

- Tenha pelo menos uma automação já executada ou agendada no seu espaço.
  Se ainda não tiver, siga
  [Agendar uma automação](agendar-uma-automacao.md).
- No **Modo Fácil**, o grupo **Acompanhar** mostra apenas o
  **Calendário**. As outras três telas aparecem ao ligar o **Modo
  Avançado**.

## Passo a passo

1. Abra **Calendário**, no grupo **Acompanhar** do menu lateral. Ele
   mostra o que está marcado para rodar e o que já rodou.

2. Alterne entre **Mês**, **Semana**, **Dia** e **Agenda** (ou use as
   teclas `M`, `S` e `D`). Em **Mostrar**, ligue ou desligue
   **Agendadas**, **Repetições** e **Execuções passadas**. Para agendar
   algo rápido, arraste um item da lateral **Automações paradas** para
   um dia do calendário.

   <!-- imagem: tela Calendário na visão Semana com automações agendadas e execuções passadas -->

3. No alto da tela, mude o seletor de modo de **Fácil** para
   **Avançado**. Três novos itens aparecem no grupo **Acompanhar**:
   **Terminais**, **Folha de ponto** e **Números**.

4. Abra **Terminais** quando quiser ver o que está rodando ao vivo. Cada
   quadro mostra o programa e o estado (**Trabalhando**, **Esperando
   você**, **Parado**, **Terminou** ou **Pronto**). Clique no quadro para
   acompanhar a tela em tempo real ou mandar texto se o programa travar.

5. Abra **Folha de ponto** para conferir horas trabalhadas e prestar
   contas por cliente ou período. No alto aparecem **Tempo total**,
   **Agente trabalhando** e **Esperando resposta**. Abaixo vêm a
   **Linha do tempo por dia** e a lista de execuções.

6. No alto da **Folha de ponto**, escolha o período (**Hoje**,
   **Semana**, **Mês** ou **Intervalo livre**) e troque **Agrupar por**
   para **Espaço** ou **Quem fez**. Em telas menores, essas escolhas ficam
   em **Filtros** e o período livre se chama **Outro**. Clique em uma
   execução para ver pausas e arquivos alterados. Se precisar enviar um
   resumo ao cliente, use **Exportar CSV** ou **Imprimir / PDF**.

   <!-- imagem: tela Folha de ponto com resumo de horas, linha do tempo por dia e botão Exportar CSV -->

7. Abra **Números** para ver o consumo consolidado. A aba
   **Resumo** traz **Automações concluídas**, **Quanto os agentes
   trabalharam**, **Quanto custou em uso** e o gráfico **Dia a dia**. Na aba
   **Quem trabalhou**, **Ver por** separa os números por **Espaço**,
   **Quem fez**, **Inteligência** ou **Pessoa**.

8. Na mesma tela **Números**, abra a aba **Quanto resta**. Ela mostra a
   parte ainda disponível em cada programa de IA. Quando o programa não
   passa esse dado, aparece **Este programa não informa quanto resta.**

## Resumo de quando abrir cada tela

| Tela | Quando abrir | Onde aparece |
| --- | --- | --- |
| **Calendário** | Conferir ou mudar datas das automações | Fácil e Avançado |
| **Terminais** | Ver um agente rodando ao vivo ou destravar | Só no Avançado |
| **Folha de ponto** | Conferir horas por espaço, dia ou pessoa e exportar | Só no Avançado |
| **Números** | Comparar uso, entregas e quanto resta da IA por período | Só no Avançado |

## Deu certo quando

- Você encontra suas automações agendadas no **Calendário**.
- Com o **Modo Avançado** ligado, consegue abrir **Terminais**,
  **Folha de ponto** e **Números** e exportar um CSV da semana.
- Ao voltar para o **Modo Fácil**, o menu volta a ficar curto, sem
  perder nenhum dado.

## Se não funcionou

- **Só aparece Calendário em Acompanhar:** mude o seletor no alto da
  tela para **Avançado**. Veja
  [Modo Fácil e Modo Avançado](../conceitos/modo-facil-e-avancado.md).
- **Folha de ponto e Números estão vazios:** eles só registram dados
  depois que pelo menos uma automação roda. Confira também se o período
  escolhido nos filtros cobre os dias em que você trabalhou.
- **Um horário na Folha de ponto ficou errado porque o computador
  dormiu:** donos e administradores podem abrir os detalhes da execução
  (depois que ela termina) e clicar em **Ajustar horário** com uma
  anotação explicando o motivo.

## Próximo passo

- [Revisar aprendizados da semana](revisar-aprendizados-da-semana.md)
  para conferir o que a IA anotou durante os trabalhos da semana.
- [Modo Fácil e Modo Avançado](../conceitos/modo-facil-e-avancado.md)
  para ver o que muda em todo o sistema ao alternar de modo.
