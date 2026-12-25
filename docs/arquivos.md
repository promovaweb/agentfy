# Onde ficam os arquivos

O Agentfy guarda tudo no computador onde ele roda. São três lugares: o programa, a
pasta de dados e as pastas dos espaços, que você escolheu.

## O programa

Fica em `~/.local/bin/agentfy`, onde o [guia de instalação](install.md) manda colocar.
Se você pôs em outra pasta, ele continua lá.

## O arquivo do serviço

Só existe depois de `agentfy service install`.

| Sistema | Onde fica |
| --- | --- |
| Linux | `~/.config/systemd/user/agentfy.service` |
| macOS | `~/Library/LaunchAgents/com.promovaweb.agentfy.plist` |

Com `--system`, o arquivo fica em `/etc/systemd/system/agentfy.service` no Linux e em
`/Library/LaunchDaemons/com.promovaweb.agentfy.plist` no macOS.

## A pasta de dados

Fica em `~/.agentfy/`, dentro da sua pasta de usuário. Pastas que começam com ponto costumam ficar escondidas no gerenciador de arquivos.

```text
~/.agentfy/
  data/           banco de dados: usuários, espaços, automações e conversas
  attachments/    arquivos que você anexou às automações
  library/        bases de conhecimento, uma pasta por base
  tasks/          de cada automação, o registro do que aconteceu e os artefatos
  brand/          logo e ícone que você enviou
  keys/           chaves que abrem as credenciais guardadas
  settings.toml   ajustes
  update/         versão anterior do programa e a cópia do banco feita na troca
  backups/        cópias das configurações de conexões, antes de cada mudança
  logs/           mensagens do serviço, no macOS
  run/, tmp/      arquivos passageiros
  limits/         último aviso de limite de uso do Claude Code
```

As subpastas aparecem conforme o uso. É normal faltarem algumas.

Não mexa nesses arquivos com o Agentfy ligado, a não ser no `settings.toml`. Deixe a
pasta num disco do próprio computador: em pasta de rede, o banco pode falhar.

### Usar outra pasta

A variável `AGENTFY_HOME` troca o lugar da pasta de dados:

```bash
AGENTFY_HOME=/dados/agentfy agentfy serve
```

Ela vale só para o comando em que aparece. Sem ela, o comando seguinte volta a usar
`~/.agentfy/`. Para o serviço, informe a pasta na instalação:

```bash
agentfy service install --home /dados/agentfy
```

Para mudar uma instalação que já existe, encerre o Agentfy e mova a pasta inteira antes
de apontar para o lugar novo.

## As pastas dos espaços

Cada espaço usa a pasta que você escolheu no cadastro. Os seus arquivos ficam nela, e o
Agentfy acrescenta estes:

```text
padaria/
  conhecimento/                  material que os agentes devem consultar
  aprendizados/
    2026-S52.md                  o que os trabalhos da semana ensinaram
  chats/
    2026-12-24-preco-do-pao/     pasta de uma conversa do Chat
  projetos/
    cardapio-de-verao/           pasta de um projeto, com a memória e as conversas
  assistentes/
    vigia-do-estoque/            pasta de um assistente, com o que ele aprendeu
  tarefas/
    2026-12-24-resuma-as-vendas-de-dezembro/
                                 pasta da automação, com o que o agente fez
  .agents/skills/                habilidades do espaço
  .claude/skills/                as mesmas habilidades, para o Claude Code
  .codex/skills/                 as mesmas habilidades, para o Codex
  skills-lock.json               lista das habilidades que você instalou
```

- **`conhecimento/`** nasce com um arquivo `LEIA-ME.md`, que você pode apagar. Coloque
  ali a tabela de preços, o manual da marca e os documentos que os agentes devem ler.
- **`aprendizados/`** tem um arquivo por semana, com o que os agentes registraram. Você
  pode corrigir um texto no próprio arquivo. O que mudar volta a pedir revisão no Agentfy
  antes de orientar os próximos trabalhos.
- **`chats/`** tem uma pasta por conversa do Chat, com a data e um nome curto. O
  arquivo `historico.md` guarda o que foi dito.
- **`projetos/`** tem uma pasta por projeto, com o arquivo `contexto.md`, a pasta
  `arquivos/` e a pasta `conversas/`.
- **`assistentes/`** tem uma pasta por assistente, com o arquivo `memoria.md` e a
  pasta `arquivos/`.
- **`tarefas/`** tem uma pasta por automação, com a data e o título. O guia
  [Jeitos de trabalhar](jeitos-de-trabalhar.md) explica quando usar o Chat, um
  projeto, um assistente ou uma automação.
- **`.agents/`, `.claude/` e `.codex/`** guardam as [habilidades](habilidades.md). Podem
  ter também arquivos seus, se você já usava esses programas na pasta.
- As conexões com outras ferramentas, quando você as cadastra para o espaço, ficam nos
  arquivos que cada programa de IA lê, como `.mcp.json` e `opencode.json`.

As habilidades que valem para todos os espaços ficam nas pastas de mesmo nome dentro da
sua pasta de usuário, como `~/.agents/skills/`.

## Fazer uma cópia de segurança

O Agentfy não faz cópia completa sozinho. A que ele guarda antes de atualizar tem só o
banco e fica no mesmo disco.

1. Encerre o Agentfy. Se ele roda como serviço, use `agentfy service stop`. Se não,
   aperte `Ctrl+C` no terminal dele. Feche também os programas de IA ligados ao Agentfy.
2. Copie a pasta de dados inteira:

   ```bash
   cp -a ~/.agentfy ~/agentfy-copia
   ```

3. Copie também as pastas dos espaços. Elas não estão dentro da pasta de dados.
4. Ligue de novo com `agentfy service start` ou `agentfy serve`.

Guarde a cópia em outro disco ou serviço, em lugar protegido: ela contém os usuários e as
credenciais. Copie sempre a pasta inteira. Sem o arquivo `keys/vault.key`, as credenciais
guardadas não abrem mais e precisam ser digitadas de novo.

## Restaurar uma cópia

1. Encerre o Agentfy.
2. Tire a pasta atual do lugar, sem apagá-la. Ela serve de volta se algo der errado.
3. Ponha a cópia com o nome `.agentfy`:

   ```bash
   mv ~/.agentfy ~/agentfy-antes
   cp -a ~/agentfy-copia ~/.agentfy
   ```

4. Ligue o Agentfy e entre com o usuário e a senha que valiam na data da cópia.

Não misture arquivos de cópias diferentes: isso pode estragar o banco. A versão do
Agentfy precisa ser a mesma da cópia ou uma mais nova.

Para desfazer uma atualização, não é preciso restaurar a cópia. Veja
[como voltar à versão anterior](install.md#atualizar).

## Apagar tudo

Isto apaga usuários, automações, conversas, anexos e artefatos, sem volta. Faça uma cópia
antes, se tiver dúvida.

1. Se usa conexões ou habilidades que valem para todos os espaços, remova-as em
   **Configurações**. Elas ficam nas pastas dos programas de IA e não saem com os passos
   seguintes.
2. Remova o serviço, se instalou:

   ```bash
   agentfy service remove
   ```

3. Se o Agentfy ainda está aberto num terminal, encerre-o com `Ctrl+C`.
4. Apague a pasta de dados e o programa:

   ```bash
   rm -r ~/.agentfy
   rm ~/.local/bin/agentfy
   ```

As pastas dos espaços continuam onde estão, com os seus arquivos. O Herdr e os programas
de IA também continuam instalados.

## Onde fica o Conhecimento

- **Do espaço**: `<pasta do espaço>/conhecimento/`.
- **Da biblioteca**: `~/.agentfy/library/<base>/`.

Cada item é um arquivo `.md`. Quando ele tem conteúdo bruto, há outro arquivo ao
lado, com o mesmo nome e o final `.raw.md`. Ao copiar ou mover por fora do Agentfy,
leve os dois. Veja mais em [conhecimento.md](conhecimento.md).

## Onde ficam as Mídias

- **Mídias gerais** (válidas em todos os espaços): `~/.agentfy/midias/` (ou
  `<AGENTFY_HOME>/midias/`).
- **Mídias do espaço**: `<pasta do espaço>/midias/`.

Cada arquivo salvo em Mídias fica no disco como fonte de verdade, com o banco
registrando metadados, `sha256` e vínculos. Veja mais em [midias.md](midias.md).
