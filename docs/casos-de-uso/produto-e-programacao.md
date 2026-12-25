# Transformar ideias em pedidos claros e cuidar do sistema

A Agenda Fácil é um sistema de marcação de horário com dois sócios. Uma sócia fala
com os clientes. O outro programa. As ideias chegavam por áudio. Metade do tempo ia
em entender o que era para fazer.

Esta página é para quem tem um sistema, um aplicativo ou um site, com ou sem
conhecimento de programação. No fim, a ideia vira um pedido claro, a mudança passa
por conferência e o cliente fica sabendo do que mudou.

## Antes de começar

- O código do sistema numa pasta do computador onde o Agentfy roda.
- Alguém que entenda do sistema, para aprovar as mudanças.
- Uma cópia de segurança do sistema e dos dados dele.

O agente de programação altera arquivos de verdade. Trabalhe na cópia de
desenvolvimento, nunca na pasta do sistema que está no ar.

## O que montar

### O espaço

Crie um espaço e aponte a pasta do código. Os agentes trabalham dentro dela. Se a
pasta guarda as versões com Git, o Agentfy mostra o que mudou. Quem é Dono ou
Administrador salva uma versão pela tela.

### O que guardar

- **O que o sistema faz e para quem**, em linguagem comum.
- **Regras que não podem quebrar**, como "ninguém marca dois horários iguais".
- **Como testar**, com os passos de um cliente comum.

### A equipe

| Agente | O que faz |
| --- | --- |
| **Descobridor de problemas do cliente** | Prepara conversas com clientes e aponta o que vale resolver |
| **Escritor de pedidos para desenvolvimento** | Transforma a ideia num pedido que o programador entende |
| **Priorizador de ideias** | Põe as ideias em ordem e explica o motivo |
| **Programador** | Corrige e altera o sistema |
| **Revisor de código** | Lê a mudança e aponta o que pode dar errado |
| **Testador** | Usa como um cliente usaria e lista o que quebrou |
| **Redator de novidades do produto** | Conta aos clientes o que mudou |

Há também especialistas na área Programação do catálogo, como o **Programador
Laravel** e o **Caçador de erros**.

## Passo a passo

1. **Crie** o espaço com a pasta do código. Veja
   [Criar o primeiro espaço](../comecar/06-primeiro-espaco.md).
2. **Contrate** o **Explicador de código** e peça uma descrição do sistema. Guarde o que
   estiver certo. Veja [Escolher e ajustar um agente](../tutoriais/escolher-e-ajustar-um-agente.md).
3. **Contrate** o Escritor de pedidos para desenvolvimento e conte a ideia a ele. Ele
   pergunta o que falta.
4. **Leia** o pedido e confirme com quem usa o sistema.
5. **Crie** uma automação com o pedido. No Modo Avançado, divida em etapas, com um agente já
   contratado em cada uma: Programador, Revisor de código e Testador. Veja
   [Montar uma equipe de agentes](../tutoriais/montar-uma-equipe-de-agentes.md).
6. **Confira** os arquivos alterados na página da automação. Veja
   [Revisar o que a IA fez](../tutoriais/revisar-o-que-a-ia-fez.md).
7. **Abra** o sistema e teste você mesmo.
8. **Coloque** no ar pelo caminho de sempre.

## Como fica a semana

- **Segunda.** O Priorizador de ideias põe em ordem o que chegou. Os sócios escolhem
  duas.
- **Terça a quinta.** Uma mudança por vez, com revisão e teste.
- **Sexta.** O Redator de novidades do produto escreve o aviso aos clientes.

## O que continua com você

- Escolher o que entra no sistema.
- Aprovar a mudança e colocar no ar.
- Cuidar dos dados reais dos clientes. Teste com dados inventados.
- Fazer cópia de segurança.

## Deu certo quando

O programador lê o pedido e começa sem perguntar nada. A mudança chega com a lista do que
foi testado.

## Se não funcionou

- **O agente mudou mais do que devia.** Peça menos por vez e diga o que ele não deve
  tocar.
- **O teste passou, mas o sistema quebrou.** Acrescente o caso que faltou em "Como
  testar".
- **Dois agentes mexeram no mesmo arquivo.** Rode uma automação de cada vez nessa
  pasta.

## Para quem é técnico

- **Versões** com Git ficam em **Arquivos**. O Agentfy salva versões na pasta e não
  envia para um repositório remoto.
- As permissões da ficha do agente são orientações. O programa de IA roda com o
  usuário do computador. Veja
  [Privacidade e segurança](../referencia/privacidade-e-seguranca.md).
- Os comandos do dia a dia estão em [Comandos](../comandos.md).

## Próximo passo

- [Montar uma equipe de agentes](../tutoriais/montar-uma-equipe-de-agentes.md).
- [Habilidades](../habilidades.md), para ensinar o jeito da sua equipe programar.
