# Instalar e atualizar o Agentfy

Este guia coloca o Agentfy para funcionar em **Linux** ou **macOS**, deixa o
programa sempre ligado e mostra como atualizar. Os comandos são digitados no
terminal do seu computador ou servidor. Se o seu computador tem Windows, comece por
[Windows (pelo WSL)](#windows-pelo-wsl).

## Onde baixar

Os comandos deste guia baixam sempre a versão mais nova, que é a recomendada. Você só
escolhe o arquivo do seu computador. Se precisar de outra versão, veja
[Instalar uma versão específica](versao-especifica.md).

| Seu computador | Arquivo |
| --- | --- |
| Linux, processador Intel ou AMD | `agentfy-linux-amd64` |
| Linux, processador ARM | `agentfy-linux-arm64` |
| Mac com chip Apple (M1 ou mais novo) | `agentfy-darwin-arm64` |
| Mac com processador Intel | `agentfy-darwin-amd64` |

Cada versão traz também o `SHA256SUMS`, uma lista de códigos que serve para
conferir se o arquivo chegou inteiro e sem alteração.

Quando o pacote do npm for publicado, a instalação também poderá ser feita com
`npm i -g @promovaweb/agentfy`.

## O que você precisa ter

1. **Um programa de IA** instalado e com a sua conta conectada:
   [Claude Code](https://docs.anthropic.com/en/docs/claude-code),
   [Codex](https://github.com/openai/codex), [OpenCode](https://opencode.ai/) ou
   Antigravity CLI. É ele que faz o trabalho.
2. **[Herdr Core](https://herdr.dev/)**, versão 0.1.23 ou mais nova. Ele abre os
   terminais onde os agentes trabalham. O próprio Agentfy o instala, como mostra
   o passo 2 de cada sistema.
3. **[Git](https://git-scm.com/downloads)** 2.45 ou mais novo, opcional, para
   guardar versões das pastas.

Sem o Herdr Core, o Agentfy abre as telas e os cadastros, mas não roda agentes.

## Linux

### 1. Baixar o Agentfy no Linux

Rode `uname -m` para saber o processador: `x86_64` usa `agentfy-linux-amd64`;
`aarch64` usa `agentfy-linux-arm64`. Se preciso, troque o nome do arquivo:

```bash
ARQUIVO="agentfy-linux-amd64"
BASE="https://github.com/promovaweb/agentfy-core/releases/latest/download"

curl -fLO "${BASE}/${ARQUIVO}"
curl -fLO "${BASE}/SHA256SUMS"
grep " ${ARQUIVO}$" SHA256SUMS | sha256sum -c -
```

A última linha precisa responder `OK`. Se não responder, apague o arquivo e baixe
de novo. Depois, coloque o programa no lugar:

```bash
mkdir -p ~/.local/bin
mv "${ARQUIVO}" ~/.local/bin/agentfy
chmod +x ~/.local/bin/agentfy
agentfy --version
```

Se o terminal responder que não conhece `agentfy`, a pasta `~/.local/bin` está
fora do `PATH`, a lista de pastas onde ele procura programas. Acrescente esta
linha ao fim do `~/.bashrc` (ou do `~/.zshrc`) e abra outro terminal:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### 2. Instalar o Herdr Core no Linux

```bash
agentfy herdr install
```

O comando mostra o que vai rodar e pede confirmação. Se preferir, use direto o
instalador oficial, que é o mesmo:

```bash
curl -fsSL https://releases.herdr.dev/core/install.sh | sh
```

Se o Herdr terminar a instalação parado, ligue-o com `agentfy herdr start`.
Depois confira tudo com `agentfy doctor`.

### 3. Abrir pela primeira vez no Linux

```bash
agentfy serve
```

O terminal mostra o endereço, a pasta de dados e um **código de instalação**.
Abra `http://127.0.0.1:4460` no navegador, digite o código e crie a sua conta, que
será a de dono. A senha tem dez caracteres ou mais. Para encerrar, volte ao
terminal e aperte `Ctrl+C`.

### 4. Deixar sempre ligado no Linux

```bash
agentfy service install
agentfy service status
```

O Agentfy passa a rodar em segundo plano, liga sozinho quando você entra no
computador e volta se cair. Não é preciso `sudo`. Para ver as últimas mensagens,
use `agentfy service logs --lines 50`.

Num servidor, onde ninguém fica com a sessão aberta, rode também o comando
abaixo. Sem ele, o serviço para quando você sai:

```bash
loginctl enable-linger "$USER"
```

Existe ainda a opção `--system`, que instala o serviço para a máquina inteira e
pede `sudo`. Nesse modo o Agentfy roda com a conta de administrador do sistema,
que tem outra pasta de dados e não enxerga os programas de IA conectados na sua
conta. Para a maioria das pessoas, o modo comum com `enable-linger` é o indicado.

### 5. Remover o serviço no Linux

```bash
agentfy service remove
```

Os seus dados continuam no disco. Para apagar tudo, veja
[Onde ficam os arquivos](arquivos.md#apagar-tudo).

### 6. Problemas comuns no Linux

- **A porta 4460 está ocupada:** escolha outra com
  `agentfy service install --port 4470`.
- **O serviço não encontra o Herdr (`hc`) ou o programa de IA:** o serviço guarda
  a lista de pastas do momento em que foi instalado. Instale o que falta, abra um
  terminal novo e rode `agentfy service install` de novo.
- **O serviço para quando você sai do servidor:** rode
  `loginctl enable-linger "$USER"`.
- **O sistema não tem systemd** (alguns contêineres e instalações do WSL): o
  `agentfy service` não funciona. Rode `agentfy serve` e deixe o terminal aberto.

## macOS

### 1. Baixar o Agentfy no macOS

Rode `uname -m`: `arm64` usa `agentfy-darwin-arm64`; `x86_64` usa
`agentfy-darwin-amd64`. Se preciso, troque o nome do arquivo:

```bash
ARQUIVO="agentfy-darwin-arm64"
BASE="https://github.com/promovaweb/agentfy-core/releases/latest/download"

curl -fLO "${BASE}/${ARQUIVO}"
curl -fLO "${BASE}/SHA256SUMS"
grep " ${ARQUIVO}$" SHA256SUMS | shasum -a 256 -c -
```

A última linha precisa responder `OK`. Se não responder, apague o arquivo e baixe
de novo. Depois, coloque o programa no lugar:

```bash
mkdir -p ~/.local/bin
mv "${ARQUIVO}" ~/.local/bin/agentfy
chmod +x ~/.local/bin/agentfy
agentfy --version
```

Se o terminal responder que não conhece `agentfy`, acrescente esta linha ao fim do
`~/.zshrc` e abra outro terminal:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

### 2. Instalar o Herdr Core no macOS

```bash
agentfy herdr install
```

O comando mostra o que vai rodar e pede confirmação. Se preferir, use direto o
instalador oficial, que é o mesmo:

```bash
curl -fsSL https://releases.herdr.dev/core/install.sh | sh
```

Se o Herdr terminar a instalação parado, ligue-o com `agentfy herdr start`.
Depois confira tudo com `agentfy doctor`.

### 3. Abrir pela primeira vez no macOS

```bash
agentfy serve
```

Abra `http://127.0.0.1:4460` no navegador, digite o código de instalação que
apareceu no terminal e crie a sua conta, que será a de dono. A senha tem dez
caracteres ou mais. Para encerrar, aperte `Ctrl+C` no terminal.

### 4. Deixar sempre ligado no macOS

```bash
agentfy service install
agentfy service status
```

O Agentfy passa a rodar em segundo plano, liga sozinho quando você entra no Mac e
volta se cair. Para ver as últimas mensagens, use
`agentfy service logs --lines 50`.

A opção `--system` instala para a máquina inteira e pede `sudo`. O Agentfy roda
então com a conta de administrador do sistema, e não com a sua. Prefira o modo
comum, em que os programas de IA conectados na sua conta funcionam.

### 5. Remover o serviço no macOS

```bash
agentfy service remove
```

Os seus dados continuam no disco. Para apagar tudo, veja
[Onde ficam os arquivos](arquivos.md#apagar-tudo).

### 6. Problemas comuns no macOS

- **O Mac diz que não pode abrir o programa porque o desenvolvedor não foi
  verificado:** confira antes o arquivo com o `SHA256SUMS`, como no passo 1.
  Depois libere a abertura:

  ```bash
  xattr -d com.apple.quarantine ~/.local/bin/agentfy
  ```

- **A porta 4460 está ocupada:** escolha outra com
  `agentfy service install --port 4470`.
- **O serviço não encontra o Herdr (`hc`) ou o programa de IA:** abra um terminal
  novo e rode `agentfy service install` de novo, para o serviço aprender as
  pastas atuais.

## Windows (pelo WSL)

No Windows, o Agentfy funciona dentro do WSL, um Linux que roda junto com o Windows.

1. [Instale o WSL](https://learn.microsoft.com/windows/wsl/install) com uma
   distribuição Linux, como o Ubuntu.
2. Abra o terminal dessa distribuição pelo menu Iniciar.
3. Siga nele a parte de [Linux](#linux), do passo 1 ao fim. O programa de IA também
   precisa ser instalado dentro do WSL.

O que muda em relação a um computador com Linux:

- **Endereço:** abra `http://localhost:4460` no navegador do próprio Windows.
- **Serviço:** o `agentfy service` precisa do systemd, que algumas instalações do WSL
  trazem desligado. A Microsoft explica
  [como ligar](https://learn.microsoft.com/windows/wsl/systemd). Sem ele, rode
  `agentfy serve`.
- **Sempre ligado:** o Agentfy só funciona enquanto o WSL estiver aberto. Deixe uma
  janela do terminal dele aberta, mesmo com o serviço instalado.
- **Arquivos:** ficam dentro do Linux. Para vê-los no Explorador de Arquivos do
  Windows, digite `\\wsl.localhost` na barra de endereço, abra a distribuição e entre
  em `home`. Prefira criar ali também as pastas dos espaços.
- **Outros aparelhos:** a rede local não alcança o WSL sem configuração extra. O
  caminho mais simples é instalar o [Tailscale](https://tailscale.com/) dentro dele.

Até a 0.9.0 havia um arquivo `.exe` para Windows. Ele não recebe mais versões. Instale
de novo pelo WSL, onde o cadastro começa do zero.

## Abrir em outros aparelhos

No começo, o Agentfy só responde no próprio computador. Para abrir no celular ou
em outra máquina da sua rede, instale o serviço de novo com o endereço que as
pessoas vão digitar:

```bash
agentfy service install --host 0.0.0.0 --public-url http://<endereço>:4460
```

No lugar de `<endereço>`, use o IP do computador na rede ou o nome dele no
[Tailscale](https://tailscale.com/), que liga os seus aparelhos numa rede só sua.

Cada `service install` grava as opções daquela vez. Se você já usa outra porta,
repita `--port` no comando.

> **Cuidado:** o Agentfy não tem HTTPS próprio. Não abra a porta 4460 direto na
> internet. Use o Tailscale ou um servidor com HTTPS na frente, como Caddy, Nginx
> ou Traefik.

## Atualizar

### Pela tela

Quando sai uma versão nova, a barra lateral avisa donos e administradores. Clique
em **Atualizar agora** e espere: a página volta sozinha em menos de um minuto. As
tarefas em andamento continuam durante a troca.

Em **Configurações › Atualizações** ficam a versão instalada, o botão **Conferir
agora**, o histórico e a opção de voltar à versão anterior.

### Pelo terminal

```bash
agentfy update check
agentfy update apply
```

`check` procura uma versão nova. `apply` baixa, confere se ela é mesmo da
Promovaweb, copia o banco de dados, troca o programa e reinicia o servidor. Se a
versão nova não abrir, a anterior volta sozinha.

Para voltar à versão de antes:

```bash
agentfy update rollback
```

Às vezes a versão anterior não consegue ler os dados de agora, e o comando recusa.
Nesse caso, `agentfy update rollback --restore-data` volta também os dados para
como estavam antes da atualização. **O que foi feito depois dela se perde.**

### À mão

Use este caminho se a atualização automática não funcionar no seu computador.

1. Pare o serviço e faça uma cópia da pasta de dados:

   ```bash
   agentfy service stop
   cp -a ~/.agentfy ~/agentfy-copia-$(date +%F)
   ```

2. Repita o passo 1 do seu sistema, que baixa a versão mais nova. O arquivo novo
   entra no lugar do antigo.
3. Ligue de novo e confira:

   ```bash
   agentfy service start
   agentfy --version
   ```

Se você não usa o serviço, encerre o `agentfy serve` com `Ctrl+C` antes da cópia e
abra-o de novo no fim. Se instalou pelo npm, quando publicado, atualize com
`npm i -g @promovaweb/agentfy@latest`.

## Ainda com problema?

Rode `agentfy doctor`. Ele confere a pasta de dados, o Herdr e os programas de IA,
e mostra o que falta. Se não resolver, pergunte no
[Discord da Promovaweb](https://promovaweb.com/discord) ou abra uma
[issue](https://github.com/promovaweb/agentfy-core/issues) com a versão, o sistema
e o resultado do `doctor`.
