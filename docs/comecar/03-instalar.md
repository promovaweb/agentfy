# Instalar o Agentfy no seu computador

Você já conferiu os requisitos e quer colocar o Agentfy para rodar sem
se perder em detalhes. No fim desta página, o programa estará instalado, o
Herdr estará ligado e o servidor pronto para abrir no navegador.

Se você nunca usou o terminal antes, não se preocupe. Você vai apenas abrir
a janela de comandos do sistema, colar os blocos abaixo na ordem e apertar
Enter.

## Antes de começar

- Confira se o seu sistema e a sua conta de IA estão prontos em
  [O que você precisa antes de instalar](02-o-que-voce-precisa.md).
- Se você usa **Windows**, instale antes o WSL com Ubuntu e abra o terminal
  do Ubuntu pelo menu Iniciar. O passo a passo completo está em
  [Windows pelo WSL](../install.md#windows-pelo-wsl).

## Passos

### 1. Baixar o Agentfy

Abra o terminal e cole o bloco do seu sistema.

**No Linux (ou no Ubuntu dentro do WSL no Windows):**

```bash
ARQUIVO="agentfy-linux-amd64"
BASE="https://github.com/promovaweb/agentfy/releases/latest/download"

curl -fLO "${BASE}/${ARQUIVO}"
curl -fLO "${BASE}/SHA256SUMS"
grep " ${ARQUIVO}$" SHA256SUMS | sha256sum -c -
```

Se o seu Linux usa processador ARM (como alguns servidores em nuvem ou
Raspberry Pi), troque `agentfy-linux-amd64` por `agentfy-linux-arm64`.

**No macOS (Mac com chip Apple M1 ou mais novo):**

```bash
ARQUIVO="agentfy-darwin-arm64"
BASE="https://github.com/promovaweb/agentfy/releases/latest/download"

curl -fLO "${BASE}/${ARQUIVO}"
curl -fLO "${BASE}/SHA256SUMS"
grep " ${ARQUIVO}$" SHA256SUMS | shasum -a 256 -c -
```

Se o seu Mac tem processador Intel, troque `agentfy-darwin-arm64` por
`agentfy-darwin-amd64`.

A última linha precisa responder `OK`. Isso confirma que o arquivo chegou
inteiro.

### 2. Colocar o programa no lugar

```bash
mkdir -p ~/.local/bin
mv "${ARQUIVO}" ~/.local/bin/agentfy
chmod +x ~/.local/bin/agentfy
agentfy --version
```

### 3. Instalar o Herdr Core

Rode o comando abaixo e confirme quando ele pedir:

```bash
agentfy herdr install
```

Se o Herdr terminar parado, ligue-o com:

```bash
agentfy herdr start
```

### 4. Conferir a instalação

```bash
agentfy doctor
```

O comando mostra se a pasta de dados, o Herdr e os programas de IA foram
encontrados.

### 5. Ligar o Agentfy pela primeira vez

```bash
agentfy serve
```

Deixe essa janela do terminal aberta. Ela vai mostrar o endereço
`http://127.0.0.1:4460` e um **código de instalação** que você vai usar no
próximo passo.

<!-- imagem: janela do terminal mostrando a saída de agentfy serve com o endereço e o código de instalação -->

### 6. Deixar sempre ligado (opcional, depois do primeiro acesso)

Quando terminar o primeiro acesso e quiser que o Agentfy ligue sozinho toda
vez que você entrar no computador, encerre o `agentfy serve` com `Ctrl+C` e
rode:

```bash
agentfy service install
agentfy service status
```

Se o Agentfy estiver num servidor na nuvem, como na StayCloud, rode também
`loginctl enable-linger "$USER"` para o serviço continuar ligado quando você
fechar a conexão. Veja todos os detalhes no
[guia completo de instalação](../install.md).

## Deu certo quando

O comando `agentfy --version` mostra o número da versão, `agentfy doctor`
mostra o Herdr pronto e `agentfy serve` imprime o endereço e o código de
instalação sem encerrar com erro.

## Se não funcionou

- **O terminal diz que não conhece `agentfy`:** a pasta `~/.local/bin` não
  está na lista de pastas do sistema. Acrescente
  `export PATH="$HOME/.local/bin:$PATH"` ao fim do arquivo `~/.bashrc` (no
  Linux) ou `~/.zshrc` (no macOS) e abra um terminal novo.
- **No Mac, o sistema bloqueia a abertura do arquivo:** depois de conferir
  que o `SHA256SUMS` deu `OK`, rode
  `xattr -d com.apple.quarantine ~/.local/bin/agentfy`.
- **A porta 4460 está ocupada:** use outra porta com
  `agentfy serve --port 4470` (ou `agentfy service install --port 4470`).

## Próximo passo

- Com o `agentfy serve` rodando, siga para
  [Fazer o primeiro acesso](04-primeiro-acesso.md).
- Para instalar uma versão anterior ou ver opções avançadas de serviço, veja
  [Instalação e serviço](../install.md) e
  [Instalar uma versão específica](../versao-especifica.md).
