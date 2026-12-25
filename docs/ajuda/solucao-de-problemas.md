# Resolver problemas comuns no Agentfy

Algo não abriu, um agente não começou ou apareceu um aviso vermelho na tela?
Procure abaixo o sintoma mais parecido com o seu para ver a causa provável e
o que fazer.

Se o problema continuar, rode `agentfy doctor` no terminal da máquina onde o
Agentfy está instalado. Ele confere a pasta de dados, o Herdr e os programas
de IA numa única saída.

## Instalação e abertura do sistema

### O terminal responde que não conhece o comando `agentfy`

- **Causa provável:** a pasta `~/.local/bin` não está no `PATH` do sistema
  ou o arquivo não ganhou permissão de execução.
- **O que fazer:**
  1. Confira se o arquivo está em `~/.local/bin/agentfy` e rode
     `chmod +x ~/.local/bin/agentfy`.
  2. Acrescente `export PATH="$HOME/.local/bin:$PATH"` ao fim de `~/.bashrc`
     (Linux) ou `~/.zshrc` (macOS).
  3. Abra uma janela nova do terminal e teste `agentfy --version`.

### No macOS, o sistema diz que não pode abrir o programa por desenvolvedor não verificado

- **Causa provável:** o macOS colocou o arquivo baixado em quarentena.
- **O que fazer:** confira antes a integridade com o arquivo `SHA256SUMS`
  conforme o [guia de instalação](../install.md#macos). Depois libere o
  arquivo rodando:

  ```bash
  xattr -d com.apple.quarantine ~/.local/bin/agentfy
  ```

### A porta 4460 está ocupada

- **Causa provável:** outro programa ou outra instância do Agentfy já está
  usando a porta 4460.
- **O que fazer:** escolha outra porta livre ao iniciar:
  `agentfy serve --port 4470` ou `agentfy service install --port 4470`.

### O navegador diz "Não foi possível falar com o servidor"

- **Causa provável:** o `agentfy serve` foi fechado ou o serviço parou.
- **O que fazer:** confira se o serviço está rodando com
  `agentfy service status`. Se estiver parado, ligue com
  `agentfy service start`. Se você não usa o serviço, rode `agentfy serve`
  no terminal.

### O serviço para quando eu fecho a conexão com o servidor Linux

- **Causa provável:** o sistema encerra os serviços do usuário quando a
  sessão termina.
- **O que fazer:** rode uma vez no terminal do servidor:

  ```bash
  loginctl enable-linger "$USER"
  ```

### O `agentfy service` não funciona no WSL ou em um contêiner

- **Causa provável:** o ambiente está sem `systemd` ligado.
- **O que fazer:** no WSL, ligue o `systemd` seguindo a documentação da
  Microsoft (link em [Windows pelo WSL](../install.md#windows-pelo-wsl)) ou
  rode `agentfy serve` deixando uma janela do terminal aberta.

## Preparo inicial e dados locais

### "Sem permissão para gravar na pasta de dados"

- **Causa provável:** o usuário que abriu o Agentfy não tem permissão de
  escrita em `~/.agentfy/` (comum se alguém rodou antes com `sudo`).
- **O que fazer:** ajuste o dono e as permissões da pasta de dados no
  terminal e clique em **Tentar de novo**.

### "O disco deste computador está sem espaço" ou aviso de "Pouco espaço livre"

- **Causa provável:** o disco onde fica `~/.agentfy/` está cheio ou com
  menos de 1 GB livre.
- **O que fazer:** libere espaço no disco da máquina. Nenhum dado é apagado
  pelo Agentfy. Depois abra **Configurações › Dados deste computador** e
  clique em **Conferir agora**.

### "O arquivo do banco não pôde ser lido" ou "Os dados são de uma versão mais nova"

- **Causa provável:** o banco de dados foi corrompido (por exemplo, por
  estar numa pasta de rede ou por queda brusca) ou você tentou abrir dados
  criados numa versão mais recente com um binário antigo.
- **O que fazer:**
  - Se o aviso falar em versão mais nova, atualize o Agentfy para a versão
    mais recente e ligue de novo.
  - Se o banco estiver danificado, encerre o servidor e restaure uma cópia
    de segurança inteira da pasta `~/.agentfy/` seguindo
    [Restaurar uma cópia](../arquivos.md#restaurar-uma-cópia). Mantenha a
    pasta de dados sempre num disco local, nunca em pasta de rede.

### "O banco está ocupado neste momento"

- **Causa provável:** outro comando do Agentfy está usando o banco ao mesmo
  tempo.
- **O que fazer:** feche outros comandos do Agentfy abertos no terminal e
  tente de novo em alguns segundos.

## Login, convites e acesso externo

### "Esse código não confere" ao criar o primeiro usuário

- **Causa provável:** erro de digitação ou o servidor foi reiniciado depois
  que você copiou o código.
- **O que fazer:** olhe o código mostrado no terminal da última vez em que
  `agentfy serve` subiu e copie novamente.

### "Muitas tentativas seguidas. Aguarde..." na tela de login

- **Causa provável:** várias tentativas de senha errada em sequência
  ativaram a proteção temporária.
- **O que fazer:** aguarde o tempo indicado na tela. Se esqueceu a senha,
  peça a um Dono ou Administrador para gerar um link em **Configurações ›
  Usuários › Gerar link de redefinição de senha**.

### "Este convite não vale mais"

- **Causa provável:** o link venceu (vale por 7 dias), já foi usado uma vez
  ou foi revogado em **Configurações › Usuários**.
- **O que fazer:** peça a um Dono ou Administrador para gerar um novo link
  em **Configurações › Convidar pessoa**.

### A página abre pelo Tailscale ou rede local, mas o login é recusado

- **Causa provável:** o endereço que você abriu no navegador é diferente do
  endereço configurado em `--public-url`.
- **O que fazer:** rode `agentfy service install --public-url <endereço>`
  usando exatamente o mesmo endereço (com `https://` ou `http://` e a porta,
  se houver) que você digita no navegador.

## Herdr e Programas de IA

### "O Herdr não está instalado" ou "O Herdr está desligado"

- **Causa provável:** o Herdr Core ainda não foi instalado ou o serviço dele
  parou. Sem ele, nenhum agente abre.
- **O que fazer:** no aviso, clique em **Resolver na Instalação** (ou **Ver
  na Instalação**, na **Visão Geral**). Se você for **Dono**, use **Instalar o Herdr** ou **Ligar o Herdr**. Pelo
  terminal, rode `agentfy herdr install` ou `agentfy herdr start`.

### "O Herdr não está respondendo"

- **Causa provável:** o processo do Herdr travou ou precisa ser reiniciado
  após uma atualização dele.
- **O que fazer:** rode `hc server restart` no terminal do servidor e depois
  clique em **Conferir de novo** em **Configurações › Instalação**.

### "Nenhum programa de IA está instalado neste computador"

- **Causa provável:** nenhum dos programas suportados (Claude Code, Codex,
  OpenCode, Antigravity CLI) foi encontrado no ambiente do servidor, ou o
  serviço do Agentfy foi instalado antes do programa de IA.
- **O que fazer:**
  1. Instale pelo menos um programa de IA e entre na sua conta por ele no
     terminal. No Windows com WSL, instale dentro do WSL.
  2. Se o Agentfy roda como serviço, abra um terminal novo e rode
     `agentfy service install` outra vez para o serviço enxergar o novo
     programa.

### O agente para em "O programa de IA não abriu" ou "demorou demais para começar"

- **Causa provável:** o programa de IA pediu login de novo, atingiu o limite
  da sua assinatura ou o comando configurado está errado.
- **O que fazer:** abra o terminal na máquina do Agentfy e rode o programa
  de IA diretamente uma vez para ver se ele pede login ou avisa limite.
  Depois clique em **Rodar de novo** na automação.

## Espaços, Acervo, Conexões e Atualizações

### "A pasta deste espaço não existe mais no servidor"

- **Causa provável:** a pasta escolhida no cadastro foi movida ou apagada
  fora do Agentfy.
- **O que fazer:** se você moveu a pasta de propósito, abra **Configurações
  › Lista de espaços**, entre no espaço, abra **Usar outra pasta**, escolha a
  pasta nova e clique em **Trocar a pasta**. Se quiser criar a pasta vazia
  de novo no mesmo lugar, clique em **Recriar a pasta**.

### No Acervo, aparece "O Google não aceitou a chave" ou "A conta chegou ao limite de uso do Google"

- **Causa provável:** a chave foi copiada pela metade, acabou de ser criada
  (pode levar um minuto para valer) ou a conta atingiu o limite temporário
  do Google.
- **O que fazer:** na aba **Configuração** da página **Acervo**, cole a
  chave novamente e clique em **Testar chave**. No caso de limite do Google,
  aguarde alguns minutos: o envio é tentado até três vezes sozinho. Se ainda
  assim ficar como **Falhou**, envie de novo.

### No Acervo, um documento aparece como "Desatualizado" ou "Falhou"

- **Causa provável:** o arquivo local mudou depois do envio, o tipo não é
  aceito pelo Google ou passou de 100 MB.
- **O que fazer:** para **Desatualizado**, reenvie o documento pela tela do
  **Acervo** (a versão antiga continua respondendo até a nova ficar
  pronta). Se **Falhou** porque o formato não foi aceito, converta para PDF,
  Markdown ou texto e envie de novo.

### Um agente de Integrações diz que o Composio não está ligado

- **Causa provável:** a conexão ainda não foi aplicada ou falta entrar na
  conta do Composio pelo terminal.
- **O que fazer:**
  1. Abra **Configurações › Conexões** (no Modo Avançado) e clique em
     **Aplicar agora** se houver mudanças pendentes.
  2. No terminal da máquina do Agentfy, rode `claude mcp login composio` e
     comece uma conversa nova. Veja mais em
     [Ligar outras ferramentas](../integracoes.md#se-não-funcionar).

### A atualização pela tela falhou

- **Causa provável:** falta de conexão com a internet, disco cheio,
  permissão de escrita no binário ou instalação feita em modo que exige
  atualização manual.
- **O que fazer:** a versão anterior continua funcionando normalmente. Leia o
  motivo em **Configurações › Atualizações**. Se precisar, atualize à mão
  seguindo [Atualizar à mão](../install.md#à-mão).
