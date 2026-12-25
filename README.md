<p align="center">
  <a href="https://promovaweb.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://promovaweb.com/promovaweb-logo-dark-586.png">
      <img alt="Promovaweb" src="https://promovaweb.com/promovaweb-logo-light-586.png" width="240">
    </picture>
  </a>
</p>

<h1 align="center">Agentfy</h1>

<p align="center">
  Peça um trabalho a um agente de IA pelo navegador e acompanhe até o resultado.
</p>

<p align="center">
  <a href="docs/install.md">Instalação</a> ·
  <a href="docs/README.md">Documentação</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://promovaweb.com/harness/">Harness</a> ·
  <a href="https://promovaweb.com/ferramentas/">Ferramentas</a> ·
  <a href="https://promovaweb.com/discord">Discord</a>
</p>

O Agentfy é um aplicativo que roda no seu computador ou servidor e transforma
pedidos em automações para agentes. Cada agente trabalha com um programa de IA, como
o Claude Code ou o Codex. Você escreve o que precisa, acompanha a conversa, responde
às perguntas do agente e recebe os arquivos e as páginas que ele fez.

![Visão Geral do Agentfy, com um pedido escrito e o espaço escolhido](docs/assets/visao-geral.png)

## O que dá para fazer

- **Trabalhar de quatro jeitos.** Converse no Chat, junte um assunto em um
  Projeto, deixe um Assistente de olho em algo ou peça uma Automação. O guia
  [Jeitos de trabalhar](docs/jeitos-de-trabalhar.md) mostra quando usar cada um.
- **Pedir e acompanhar.** Um pedido solto abre uma conversa. Um trabalho com
  entrega vira uma automação, com conversa, arquivos e o que mudou. O quadro
  mostra o que está parado, rodando ou à sua espera.
- **Escolher o formato do resultado.** Além da conversa, o agente pode entregar
  um de quinze tipos de página: relatório, tabela, apresentação, galeria e outros. O
  [catálogo](docs/catalogo.md) traz mais tipos para instalar.
- **Montar uma equipe.** Contrate agentes a partir de 56 vagas prontas, do
  [catálogo](docs/catalogo.md) ou do zero. Cada um tem a própria ficha e lembra o que você anotou.
- **Agendar.** Uma automação roda na hora marcada, uma vez ou com repetição,
  enquanto o Agentfy estiver ligado.
- **Separar por cliente ou projeto.** Cada espaço tem a sua pasta, as suas pessoas
  e uma pasta `conhecimento/`, com o que os agentes devem consultar.
- **Trabalhar com outras pessoas.** Convide por link, com o papel de dono,
  administrador ou membro.

![Menu com os formatos de resultado que podem ser pedidos ao agente](docs/assets/formatos-de-resultado.png)

![Automação em execução, com a conversa à esquerda e a apresentação pedida à direita](docs/assets/tarefa-em-execucao.png)

## Antes de instalar

| Você precisa de                                                                                                                                                                      | Para quê                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------- |
| [Herdr Core](https://herdr.dev/) (`hc`) 0.1.23 ou mais novo                                                                                                                          | abrir os terminais onde os agentes trabalham |
| Um programa de IA, como [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [Codex](https://github.com/openai/codex), [OpenCode](https://opencode.ai/) ou Antigravity CLI | fazer o trabalho pedido                      |
| [Git](https://git-scm.com/downloads) 2.45 ou mais novo, opcional                                                                                                                     | guardar versões das pastas                   |

Depois de instalar o Agentfy, rode `agentfy herdr install` para ele instalar o Herdr
Core. O Agentfy funciona em Linux e macOS. No Windows, ele roda dentro do
[WSL](docs/install.md#windows-pelo-wsl).

## Instalação

Baixe o arquivo do seu sistema na
[versão mais nova](https://github.com/promovaweb/agentfy/releases/latest).

| Sistema | Arquivo | Onde colocar |
| --- | --- | --- |
| [Linux](docs/install.md#linux) | `agentfy-linux-amd64` ou `agentfy-linux-arm64` | `~/.local/bin/agentfy` |
| [macOS](docs/install.md#macos) | `agentfy-darwin-arm64` ou `agentfy-darwin-amd64` | `~/.local/bin/agentfy` |
| [Windows, pelo WSL](docs/install.md#windows-pelo-wsl) | os mesmos do Linux | `~/.local/bin/agentfy`, dentro do WSL |

O [guia de instalação](docs/install.md) traz os endereços, a conferência do
arquivo e os problemas comuns de cada sistema. Para usar uma versão que não seja a
mais nova, veja [Instalar uma versão específica](docs/versao-especifica.md).

## Primeiros passos

1. Ligue o Agentfy:

   ```bash
   agentfy serve
   ```

2. Abra `http://127.0.0.1:4460`, digite o código que apareceu no terminal e crie
   a sua conta. A senha tem dez caracteres ou mais.
3. Em **Configurações**, crie um espaço: dê um nome e escolha a pasta do cliente
   ou do projeto.
4. Na **Visão Geral**, escreva o pedido, escolha o formato e clique em **Enviar**.

Se algo não funcionar, `agentfy doctor` confere a instalação e o Herdr.

## Deixar sempre ligado

```bash
agentfy service install
agentfy service status
```

O Agentfy passa a subir sozinho quando você entra no computador. Para usar outra
porta, abrir na rede local ou subir antes do login, veja o
[guia de instalação](docs/install.md).

O Agentfy não tem HTTPS próprio. Não abra a porta direto na internet: use uma rede
privada, como o [Tailscale](https://tailscale.com/), ou um proxy com HTTPS. O
[guia do Tailscale](docs/tailscale.md) mostra o passo a passo.

## Atualizar

Quando sai uma versão nova, a barra lateral avisa donos e administradores, com o
botão **Atualizar agora**. Pelo terminal:

```bash
agentfy update check
agentfy update apply
agentfy update rollback
```

A assinatura da versão é conferida e o banco é copiado antes da troca. Os agentes
continuam trabalhando no Herdr. `rollback` volta à versão anterior.

## Usar com a sua marca

Troque o nome, o logo, o ícone e as cores em **Configurações › Aparência**, ou
pelo terminal:

```bash
agentfy brand set --name "Oficina Norte"
agentfy brand logo set --slot light --file ./logo.png
agentfy brand palette blue
```

O logo é PNG ou JPEG, com até 1 MiB. Se uma cor deixar o texto difícil de ler, o
Agentfy a ajusta e mostra o que mudou.

## Pelo terminal

```bash
agentfy spaces create --name "Padaria" --path /srv/clientes/padaria
agentfy spaces list
agentfy automations create --space <id> --text "Resuma as vendas de dezembro" --run
agentfy automations list
```

Todo comando aceita `--help` e `--json`. O [guia de comandos](docs/comandos.md) mostra
os mais usados e os [códigos de saída](docs/comandos.md#códigos-de-saída), para scripts.

## Ligar a outros programas de IA

O Agentfy tem um servidor MCP, a ligação que deixa outro programa de IA consultar
e criar automações. Para um programa na mesma máquina, acrescente à configuração
dele:

```json
{
  "mcpServers": {
    "agentfy": {
      "command": "agentfy",
      "args": ["mcp"]
    }
  }
}
```

Programas de outra máquina, o ChatGPT e o Claude usam o endereço do Agentfy
terminado em `/mcp`, com chave de acesso ou autorização na tela. O ChatGPT e o
Claude pedem HTTPS. O passo a passo está em **Configurações › Ligar ao ChatGPT e ao
Claude**.

## Ensinar os agentes

Uma habilidade ensina o agente a fazer um tipo de trabalho. Oito já vêm prontas, e você
acrescenta outras em **Configurações › Habilidades**. Veja o
[guia de habilidades](docs/habilidades.md).

## Onde ficam os seus dados

Usuários, automações, anexos e configurações ficam em `~/.agentfy/`, na máquina
onde o Agentfy roda. A variável `AGENTFY_HOME` troca essa pasta. Os arquivos dos
espaços continuam nas pastas que você escolheu.

O texto dos pedidos e os arquivos que o agente lê seguem para o programa de IA que
você usa, conforme as regras dele.

O Agentfy não faz cópia de segurança sozinho. Encerre o servidor e copie a pasta
inteira, inclusive `keys/vault.key`, que abre as credenciais guardadas. O passo a
passo e a lista do que há em cada pasta estão em
[Onde ficam os arquivos](docs/arquivos.md#fazer-uma-cópia-de-segurança).

## Suporte

- **Dúvidas:** [Discord da Promovaweb](https://promovaweb.com/discord).
- **Problemas e pedidos:** abra uma
  [issue](https://github.com/promovaweb/agentfy/issues). Inclua a versão, o
  sistema e o resultado de `agentfy doctor`.
- **Novidades:** [CHANGELOG.md](CHANGELOG.md).

Para melhorar as habilidades dos agentes, leia o [guia de contribuição](CONTRIBUTING.md).

## Licença

O Agentfy é proprietário: o código é fechado e os binários distribuídos pela
Promovaweb podem ser instalados e usados. Os termos estão em [LICENSE](LICENSE) e não concedem o
uso do nome e do logo do Agentfy nem da marca Promovaweb. Os textos das habilidades, em
[`skills/`](skills/), têm licença [MIT](skills/LICENSE).
