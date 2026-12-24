# Instalar uma versão específica

O recomendado é usar sempre a versão mais nova, que o [guia de instalação](install.md)
baixa sozinho. Este guia serve para dois casos:

- voltar a uma versão que funcionava melhor para você;
- deixar várias máquinas com a mesma versão.

Se você acabou de atualizar e quer só desfazer, não precisa baixar nada: use
`agentfy update rollback`, explicado em [Atualizar](install.md#atualizar).

## Escolher a versão

A página de [releases](https://github.com/promovaweb/agentfy-core/releases) lista as
versões com os arquivos de cada uma. O
[CHANGELOG](https://github.com/promovaweb/agentfy-core/blob/main/CHANGELOG.md) conta o
que mudou. Para saber qual está instalada, rode `agentfy --version`.

## Antes de voltar a uma versão mais antiga

> **Cuidado:** os dados usados por uma versão mais nova podem não abrir numa mais
> antiga. Trocar só o programa pode deixar o Agentfy sem abrir.

Escolha um destes caminhos:

- **A versão que você quer é a de antes da última atualização:** use
  `agentfy update rollback`. Se os dados não servirem, o comando avisa e explica como
  voltar também a cópia deles.
- **É uma versão mais antiga que essa:** restaure uma cópia da pasta de dados feita
  naquela versão, como em
  [Restaurar uma cópia](arquivos.md#restaurar-uma-cópia). O que foi feito depois da
  cópia se perde.

Nos dois casos, [faça uma cópia de segurança](arquivos.md#fazer-uma-cópia-de-segurança)
dos dados de agora antes de começar.

## Baixar e conferir

1. Se o Agentfy está ligado, encerre-o com `agentfy service stop` ou, no terminal
   dele, com `Ctrl+C`.
2. Troque `<versão>` pelo número sem o `v` e escolha o arquivo do seu computador na
   [tabela do guia de instalação](install.md#onde-baixar):

   ```bash
   VERSAO="<versão>"
   ARQUIVO="agentfy-linux-amd64"
   BASE="https://github.com/promovaweb/agentfy-core/releases/download/v${VERSAO}"

   curl -fLO "${BASE}/${ARQUIVO}"
   curl -fLO "${BASE}/SHA256SUMS"
   grep " ${ARQUIVO}$" SHA256SUMS | sha256sum -c -
   ```

   No macOS, troque `sha256sum -c -` por `shasum -a 256 -c -`. A última linha precisa
   responder `OK`. Se não responder, apague o arquivo e baixe de novo.
3. Coloque o programa no lugar e confira o número:

   ```bash
   mkdir -p ~/.local/bin
   mv "${ARQUIVO}" ~/.local/bin/agentfy
   chmod +x ~/.local/bin/agentfy
   agentfy --version
   ```

4. Se for voltar a uma versão mais antiga, restaure agora a cópia dos dados.
5. Ligue de novo com `agentfy service start` ou `agentfy serve`.

O Agentfy continua avisando quando há versão nova, e só atualiza quando alguém pede.
Para manter várias máquinas iguais, não clique em **Atualizar agora** em só uma delas.
