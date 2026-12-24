# Onde ficam os arquivos

O Agentfy guarda tudo no computador onde ele roda. São três lugares: o programa, a
pasta de dados e as pastas dos espaços, que você escolheu.

## O programa

| Sistema | Onde fica |
| --- | --- |
| Linux e macOS | `~/.local/bin/agentfy` |
| Windows | `%LOCALAPPDATA%\Agentfy\agentfy.exe` |

É onde o [guia de instalação](install.md) manda colocar. Se você pôs em outra pasta,
ele continua lá.

## O arquivo do serviço

Só existe depois de `agentfy service install`.

| Sistema | Onde fica |
| --- | --- |
| Linux | `~/.config/systemd/user/agentfy.service` |
| macOS | `~/Library/LaunchAgents/com.promovaweb.agentfy.plist` |
| Windows | tarefa `agentfy`, no Agendador de Tarefas |

Com `--system`, o arquivo fica em `/etc/systemd/system/agentfy.service` no Linux e em
`/Library/LaunchDaemons/com.promovaweb.agentfy.plist` no macOS.

## A pasta de dados

Fica em `~/.agentfy/` no Linux e no macOS, e em `%USERPROFILE%\.agentfy` no Windows.
Pastas que começam com ponto costumam ficar escondidas no gerenciador de arquivos.

```text
~/.agentfy/
  data/           banco de dados: usuários, espaços, tarefas e conversas
  attachments/    arquivos que você anexou às tarefas
  tasks/          de cada tarefa, o registro do que aconteceu e os artefatos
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

A variável `AGENTFY_HOME` troca o lugar da pasta de dados. No Linux e no macOS:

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
  tarefas/
    2026-12-24-resuma-as-vendas-de-dezembro/
                                 pasta da tarefa, com o que o agente fez
  .agents/skills/                habilidades do espaço
  .claude/skills/                as mesmas habilidades, para o Claude Code
  .codex/skills/                 as mesmas habilidades, para o Codex
  skills-lock.json               lista das habilidades que você instalou
```

- **`conhecimento/`** nasce com um arquivo `LEIA-ME.md`, que você pode apagar. Coloque
  ali a tabela de preços, o manual da marca e os documentos que os agentes devem ler.
- **`tarefas/`** tem uma pasta por tarefa, com a data e o título.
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
2. Copie a pasta de dados inteira. No Linux e no macOS:

   ```bash
   cp -a ~/.agentfy ~/agentfy-copia
   ```

   No Windows:

   ```powershell
   Copy-Item -Recurse "$env:USERPROFILE\.agentfy" "$env:USERPROFILE\agentfy-copia"
   ```

3. Copie também as pastas dos espaços. Elas não estão dentro da pasta de dados.
4. Ligue de novo com `agentfy service start` ou `agentfy serve`.

Guarde a cópia em outro disco ou serviço, em lugar protegido: ela contém os usuários e as
credenciais. Copie sempre a pasta inteira. Sem o arquivo `keys/vault.key`, as credenciais
guardadas não abrem mais e precisam ser digitadas de novo.

## Restaurar uma cópia

1. Encerre o Agentfy.
2. Tire a pasta atual do lugar, sem apagá-la. Ela serve de volta se algo der errado.
3. Ponha a cópia com o nome `.agentfy`. No Linux e no macOS:

   ```bash
   mv ~/.agentfy ~/agentfy-antes
   cp -a ~/agentfy-copia ~/.agentfy
   ```

   No Windows:

   ```powershell
   Rename-Item "$env:USERPROFILE\.agentfy" "agentfy-antes"
   Copy-Item -Recurse "$env:USERPROFILE\agentfy-copia" "$env:USERPROFILE\.agentfy"
   ```

4. Ligue o Agentfy e entre com o usuário e a senha que valiam na data da cópia.

Não misture arquivos de cópias diferentes: isso pode estragar o banco. A versão do
Agentfy precisa ser a mesma da cópia ou uma mais nova.

Para desfazer uma atualização, não é preciso restaurar a cópia. Veja
[como voltar à versão anterior](install.md#atualizar).

## Apagar tudo

Isto apaga usuários, tarefas, conversas, anexos e artefatos, sem volta. Faça uma cópia
antes, se tiver dúvida.

1. Se usa conexões ou habilidades que valem para todos os espaços, remova-as em
   **Configurações**. Elas ficam nas pastas dos programas de IA e não saem com os passos
   seguintes.
2. Remova o serviço, se instalou:

   ```bash
   agentfy service remove
   ```

3. Se o Agentfy ainda está aberto num terminal, encerre-o com `Ctrl+C`.
4. Apague a pasta de dados e o programa. No Linux e no macOS:

   ```bash
   rm -r ~/.agentfy
   rm ~/.local/bin/agentfy
   ```

   No Windows:

   ```powershell
   Remove-Item -Recurse "$env:USERPROFILE\.agentfy"
   Remove-Item -Recurse "$env:LOCALAPPDATA\Agentfy"
   ```

As pastas dos espaços continuam onde estão, com os seus arquivos. O Herdr e os programas
de IA também continuam instalados.
