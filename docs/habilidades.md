# Habilidades

Você quer que a IA monte uma planilha de custos bem organizada, revise um
documento no Word ou confira o visual de uma página antes de enviar ao cliente,
sem precisar explicar o passo a passo toda vez. Uma **habilidade** é um texto
de instruções que ensina o agente a fazer um tipo específico de trabalho. O
agente lê essas instruções quando o pedido combina com elas.

## Para um espaço ou para todos

Cada habilidade instalada vale para um destes lugares:

- **Um espaço só:** clique na engrenagem ao lado do nome do espaço, no alto da
  tela, e abra **Habilidades** no menu lateral do espaço. A habilidade fica
  guardada dentro da pasta daquele negócio.
- **Todos os espaços:** abra **Configurações › Habilidades** no menu lateral
  principal. A habilidade fica disponível para qualquer espaço.

Prefira instalar dentro do espaço quando a habilidade só serve a um cliente.
Se houver duas habilidades com o mesmo nome, a do espaço tem preferência.
Donos e administradores instalam, atualizam e removem habilidades; membros
podem consultar a lista do espaço onde participam.

## Ver o que já está instalado

Ao abrir **Habilidades**, a aba **Instaladas** mostra tudo o que os agentes
desse lugar já sabem fazer: nome e resumo em português, origem, versão curta,
programas de IA habilitados, tamanho ocupado e estado (**Em dia**,
**Atualização disponível** ou **Vem com o Agentfy**).

![Tela de Habilidades na aba Instaladas mostrando a tabela com resumo, versão curta, programas de IA, tamanho e estado](assets/habilidades-instaladas.png)

Você pode marcar várias habilidades de terceiros nas caixas à esquerda para
atualizar ou remover todas de uma vez. As habilidades que vêm com o sistema
continuam protegidas e não são removidas. Ao escrever um pedido no Chat ou em
uma automação, digite `/` para escolher rapidamente uma habilidade instalada.

## Escolher habilidades recomendadas

Na aba **Recomendadas**, o Agentfy reúne um catálogo pronto de habilidades
testadas para documentos, planilhas, apresentações, acabamento visual, textos,
vendas, pesquisa e ferramentas da Promovaweb.

1. Use a busca, o filtro de categoria ou o filtro **Ajuda em** (Artefatos,
   Conteúdo ou Trabalho) para encontrar o que precisa.
2. Marque quantas habilidades quiser, ou clique em **Marcar as recomendadas**
   para selecionar o pacote sugerido de uma vez.
3. Confira quais programas de IA estão ligados na barra logo acima da lista.
4. Clique em **Instalar habilidades** (o botão mostra quantas estão marcadas).

![Aba Recomendadas com quatro habilidades marcadas, filtros por categoria e barra de instalação em lote](assets/habilidades-recomendadas.png)

## Instalar várias de uma vez

Quando você dispara a instalação de uma ou mais habilidades, um quadro de
acompanhamento aparece no alto da tela com a barra de progresso geral e o
estado de cada item (**Na fila**, **Instalando**, **Pronta** ou **Falhou**).

![Quadro de instalação em lote mostrando barra de progresso geral e cada habilidade com seu estado](assets/habilidades-instalacao-em-lote.png)

Você não precisa ficar parado esperando: a instalação continua rodando nos
bastidores mesmo se você mudar de tela. Se uma habilidade falhar por falta de
conexão ou erro no endereço, as outras seguem normalmente e continuam visíveis
no quadro.

## Colar o nome ou endereço de outra habilidade

Se alguém recomendou uma habilidade que não está no catálogo, abra a aba
**Colar nome**.

1. Cole o nome no formato `dono/repositório`, `dono/repositório@habilidade`, um
   endereço do GitHub ou o comando completo de instalação. Caminhos de pastas
   do computador não são aceitos.
2. Escolha os programas de IA que vão ler a habilidade.
3. Clique em **Conferir habilidade**. A tela mostra a prévia das
   habilidades encontradas no repositório, indica quais já estão instaladas e
   avisa quando alguma delas roda comandos sozinha.
4. Marque as que deseja trazer e clique em **Instalar**.

![Aba Colar nome com um repositório preenchido e a prévia das habilidades prontas para instalar](assets/habilidades-colar-nome.png)

> **Leia antes de instalar.** Uma habilidade vira instrução para o agente, que
> trabalha com os seus arquivos. Instale só as de quem você confia.

## Abrir a ficha da habilidade

Clique em qualquer linha da tabela **Instaladas** para abrir a ficha lateral da
habilidade. Nela você encontra:

- resumo do que ela faz, origem, versão curta, data da última conferência e
  tamanho em disco;
- interruptores para ligar ou desligar quais programas de IA podem usar aquela
  habilidade;
- aviso de atenção no topo quando a habilidade roda comandos sozinha ao fim de
  cada resposta;
- o texto completo das instruções, inclusive para as oito habilidades que já
  vêm com o Agentfy;
- o histórico de instalações, atualizações e conferências daquela habilidade,
  além dos botões para atualizar ou remover.

![Ficha lateral de uma habilidade com resumo, versão, programas de IA, instruções completas e histórico](assets/habilidades-ficha.png)

## Conferir atualizações e avisos no sino

O Agentfy confere de tempos em tempos se saiu versão nova para as habilidades
instaladas. A conferência acontece em uma pasta separada, sem mexer nos
arquivos que os agentes estão usando.

Quando há novidade, uma faixa no alto da tela **Habilidades** mostra quantas
habilidades têm atualização, libera o botão **Atualizar todas** quando há mais
de uma e coloca um botão **Atualizar** direto na linha de cada habilidade
desatualizada. Você também pode clicar em **Conferir agora** sempre que quiser
verificar na hora.

![Tela de Habilidades exibindo a faixa de atualização disponível no topo e o botão Atualizar na linha](assets/habilidades-atualizacao-disponivel.png)

Para que você não precise ficar conferindo manualmente, o Agentfy envia um
único aviso resumido no sino para cada lugar (um espaço ou todos os espaços),
mostrando quantas habilidades têm atualização. Clicar no aviso leva direto para
a tela certa.

![Menu do sino aberto mostrando o aviso consolidado de atualização de habilidade no espaço Padaria](assets/sino-aviso-habilidades.png)

O intervalo automático padrão é de 6 horas e pode ser ajustado em
`settings.toml` (de 1 a 720 horas, ou `0` para desligar):

```toml
[skills]
check_hours = 6
```

## Quando falta o Node.js no servidor

Para instalar, conferir atualizações ou atualizar habilidades de terceiros, o
Agentfy usa o [Node.js](https://nodejs.org/). Ele procura o programa
automaticamente nos caminhos comuns da máquina (`PATH`, `mise`, `nvm`, `volta`,
`/usr/local/bin` e `/opt/homebrew/bin`).

Se o Node.js não estiver instalado no computador onde o Agentfy roda, a tela de
**Habilidades** mostra um aviso claro no topo explicando o que falta e desativa
os botões de instalar, conferir e atualizar até que o Node.js seja instalado.
Você continua podendo ver as habilidades já instaladas e ler a ficha de cada
uma.

## As habilidades do sistema

Oito habilidades já vêm prontas para ensinar os agentes a trabalhar dentro do
Agentfy. Elas não podem ser removidas e o sistema cuida de mantê-las em dia
antes de cada automação.

| Habilidade              | O que ensina                                                        |
| ----------------------- | ------------------------------------------------------------------- |
| `agentfy`               | por onde começar: ler o espaço, a automação e as outras habilidades |
| `agentfy-artifacts`     | fazer e atualizar as páginas com o resultado da automação           |
| `agentfy-collaborators` | criar e ajustar agentes da equipe conversando com você              |
| `agentfy-files`         | encontrar os arquivos do espaço, os anexos e os grupos de arquivos  |
| `agentfy-questions`     | fazer perguntas claras quando falta uma informação                  |
| `agentfy-schedule`      | lidar com rotinas e automações agendadas                            |
| `agentfy-team-chat`     | ler e escrever comentários na automação                             |
| `agentfy-timesheet`     | registrar o andamento para a folha de ponto                         |

A `agentfy-artifacts` usa os [tipos de artefato](catalogo.md) instalados,
também os que você acrescentar do catálogo. Se preferir desligar a gravação
automática dessas habilidades em um espaço, use a opção nas configurações
avançadas de **Habilidades** ou o comando:

```bash
agentfy system-skills config --space <id> --auto-sync=false
```

## Pelo terminal

Quem prefere usar o terminal encontra todas as mesmas operações em
`agentfy skills`:

```bash
agentfy skills catalog --recommended
agentfy skills install --from-catalog hallmark --from-catalog docx --space <id> --yes
agentfy skills preview promovaweb/herdrfy --space <id>
agentfy skills install promovaweb/herdrfy --skill herdrfy --space <id>
agentfy skills list --space <id>
agentfy skills show hallmark --content --space <id>
agentfy skills check --space <id>
agentfy skills check --status --space <id>
agentfy skills update --space <id>
agentfy skills history --space <id>
agentfy skills clis herdrfy --cli claude-code --cli codex --space <id>
agentfy skills remove herdrfy --space <id>
```

Os nomes dos programas de IA aceitos em `--cli` são `claude-code`, `codex`,
`opencode` e `antigravity-cli`. Em qualquer comando acima, troque
`--space <id>` por `--global` para cuidar das habilidades que valem para todos
os espaços.

## Contribuir

Os textos das habilidades do sistema ficam em
[agentfy/skills](https://github.com/promovaweb/agentfy/tree/main/skills).
Encontrou um erro ou tem uma ideia? Abra uma
[issue](https://github.com/promovaweb/agentfy/issues) com o nome da habilidade,
o que você pediu, o que o agente fez e o que esperava que ele fizesse.
