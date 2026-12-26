# Habilidades

Uma habilidade é um texto de instruções que ensina o agente a fazer um tipo de
trabalho: escrever um post, conferir um site, montar um relatório. O agente a lê
quando o pedido combina com ela. Em inglês, o nome é *skill*.

## As habilidades do sistema

Oito habilidades ensinam os agentes a trabalhar dentro do Agentfy. Elas não podem
ser removidas.

| Habilidade              | O que ensina                                                        |
| ----------------------- | ------------------------------------------------------------------- |
| `agentfy`               | por onde começar: ler o espaço, a automação e as outras habilidades |
| `agentfy-artifacts`     | fazer e atualizar as páginas com o resultado da automação           |
| `agentfy-collaborators` | criar e ajustar agentes da equipe conversando com você              |
| `agentfy-files`         | encontrar os arquivos do espaço, os anexos e os kits                |
| `agentfy-questions`     | fazer perguntas claras quando falta uma informação                  |
| `agentfy-schedule`      | lidar com rotinas e automações agendadas                            |
| `agentfy-team-chat`     | ler e escrever comentários na automação                             |
| `agentfy-timesheet`     | registrar o andamento para a folha de ponto                         |

A `agentfy-artifacts` usa os [tipos de artefato](catalogo.md) instalados, também os que
você acrescentar do catálogo.

O Agentfy as coloca na pasta do espaço antes de cada automação começar. Você não
precisa fazer nada. Para conferir ou gravar na hora:

```bash
agentfy system-skills list --space <id>
agentfy system-skills sync --space <id>
```

Na lista, `synced` quer dizer em dia, `outdated` desatualizada e `missing` ainda não
gravada. `conflict` avisa que existe na pasta uma habilidade sua com o mesmo nome. O
Agentfy não mexe nela: renomeie a sua e rode `sync` outra vez.

Se preferir que nada seja gravado sozinho num espaço, desligue:

```bash
agentfy system-skills config --space <id> --auto-sync=false
```

Pela tela, o mesmo ajuste está em **Configurações › Habilidades**, nas opções
avançadas das habilidades do sistema.

## Para todos ou para um espaço

Cada habilidade instalada vale para um destes lugares:

- **Todos os espaços:** ela fica na sua pasta de usuário. Nos comandos, use
  `--global`.
- **Um espaço:** ela fica dentro da pasta dele. Nos comandos, use `--space <id>`. O
  código do espaço aparece em `agentfy spaces list`.

Prefira instalar por espaço quando a habilidade só serve a um cliente. Se houver
duas com o mesmo nome, a do espaço tem preferência nas sugestões.

## Pela tela

Abra **Configurações › Habilidades**. Donos e administradores podem mudar; membros
só consultam.

1. Em **Vale para**, escolha todos os espaços ou um deles.
2. Clique em **Acrescentar habilidade**. Escolha uma das sugestões, ou use
   **Acrescentar de outro lugar** e informe um repositório do GitHub.
3. Ao informar um repositório, marque os programas de IA que vão usar a habilidade
   e clique em **Conferir antes de instalar**, para ver o que há nele.

Na lista do que já está instalado ficam os botões para atualizar e remover. Ao
escrever um pedido, digite `/` para ver as habilidades disponíveis.

## Catálogo de habilidades recomendadas

O Agentfy traz um catálogo embutido de habilidades recomendadas para documentos,
páginas, acabamento visual, textos e marketing, vendas, apresentações, pesquisa
e ferramentas da Promovaweb. Pelo terminal:

```bash
agentfy skills catalog --recommended
agentfy skills install --from-catalog hallmark --from-catalog docx --space <id> --yes
```

Você também pode colar direto o endereço do repositório (`dono/repo`,
`dono/repo@skill`, URL do GitHub ou o comando completo `npx skills add ...`)
tanto em `preview` quanto em `install`. Caminhos locais nunca são aceitos.

## Conferência de atualizações e avisos

O servidor confere periodicamente se há versão nova para as habilidades de
terceiros instaladas (em pasta temporária isolada, sem alterar os arquivos em
uso) e envia um único aviso consolidado no sino (`skill-update`) por lugar
(o espaço ou todos os espaços) com a contagem de habilidades com atualização,
que se atualiza no lugar em vez de somar novas entradas. O intervalo é
configurado em `settings.toml`:

```toml
[skills]
check_hours = 6 # padrão: 6 horas (1 a 720); 0 desliga a conferência automática
```

Para conferir na hora ou ver o histórico de operações:

```bash
agentfy skills check --space <id>
agentfy skills check --status --space <id>
agentfy skills history --space <id>
agentfy skills show hallmark --content --space <id>
```

Na interface web, o Gerenciador do espaço (`/admin/spaces/:id/skills`) e a tela
global (`/admin/skills`) trazem abas de Instaladas, Recomendadas e Colar nome,
leitura das instruções (`SKILL.md`, inclusive das habilidades embutidas do
sistema) e conferência manual de atualizações.

## Pelo terminal

A instalação, a atualização e a remoção usam o `npx`, que vem com o
[Node.js](https://nodejs.org/). O Agentfy procura o `npx` no `PATH` e nos
caminhos usuais de Node (`mise`, `nvm`, `volta`, `/usr/local/bin`,
`/opt/homebrew/bin`). Instale o Node.js antes, se ainda não tem.

Ver o que há num repositório, sem instalar:

```bash
agentfy skills preview promovaweb/herdrfy --space <id>
```

Instalar uma habilidade. Sem `--skill`, entram todas as do repositório:

```bash
agentfy skills install promovaweb/herdrfy --skill herdrfy --space <id>
```

Listar e ver os detalhes:

```bash
agentfy skills list --space <id>
agentfy skills show herdrfy --space <id>
```

Atualizar uma ou, sem o nome, todas as que você instalou:

```bash
agentfy skills update herdrfy --space <id>
agentfy skills update --space <id>
```

Escolher quais programas de IA usam a habilidade. A lista informada substitui a
anterior:

```bash
agentfy skills clis herdrfy --cli claude-code --cli codex --space <id>
```

Os nomes dos programas são `claude-code`, `codex`, `opencode` e `antigravity-cli`.

Remover:

```bash
agentfy skills remove herdrfy --space <id>
```

Em todos esses comandos, troque `--space <id>` por `--global` para tratar das
habilidades que valem para todos os espaços.

> **Leia antes de instalar.** Uma habilidade vira instrução para o agente, que
> trabalha com os seus arquivos. Instale só as de quem você confia.

## Contribuir

Os textos das habilidades do sistema ficam em
[agentfy/skills](https://github.com/promovaweb/agentfy/tree/main/skills).
Encontrou um erro ou tem uma ideia? Abra uma
[issue](https://github.com/promovaweb/agentfy/issues) com o nome da habilidade, o
que você pediu, o que o agente fez e o que esperava que ele fizesse. Você também pode
propor a mudança no texto por um *pull request*.
