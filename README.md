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
  Converse, organize projetos, deixe assistentes de olho e automatize trabalhos com
  agentes de IA, pelo navegador.
</p>

<p align="center">
  <a href="docs/install.md">Instalação</a> ·
  <a href="docs/README.md">Documentação</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://promovaweb.com/harness/">Harness</a> ·
  <a href="https://promovaweb.com/ferramentas/">Ferramentas</a> ·
  <a href="https://promovaweb.com/discord">Discord</a>
</p>

O Agentfy é um aplicativo que roda no seu computador ou servidor e ajuda você a
trabalhar com IA. Cada trabalho é feito por um programa de IA que você já usa, como
o Claude Code ou o Codex. Você pede pelo navegador, acompanha a conversa, responde
às perguntas e recebe os arquivos e as páginas que ficaram prontos.

![Visão Geral do Agentfy, com um pedido escrito e o espaço escolhido](docs/assets/visao-geral.png)

## Quatro jeitos de trabalhar

| Jeito | Para quê | Exemplo |
| --- | --- | --- |
| **Chat** | conversar com a IA sobre qualquer coisa | "Me ajude a responder este cliente" |
| **Projetos** | juntar conversas, arquivos e agentes de um assunto que dura | o cardápio de verão da padaria |
| **Assistentes** | deixar a IA de olho em algo e avisar quando houver novidade | conferir o estoque a cada hora |
| **Automações** | pedir um trabalho com começo, meio e fim, na hora ou agendado | o relatório de vendas toda segunda |

O botão **Novo**, no alto do menu, cria qualquer um dos quatro. O guia
[Jeitos de trabalhar](docs/jeitos-de-trabalhar.md) mostra quando usar cada um.

## O que mais dá para fazer

- **Escolher o formato do resultado.** Além da conversa, o agente pode entregar
  um de quinze tipos de página: relatório, tabela, apresentação, galeria e outros. O
  [catálogo](docs/catalogo.md) traz mais tipos para instalar.
- **Montar uma equipe.** O [catálogo](docs/catalogo.md) traz 322 agentes prontos
  em vinte áreas, de programação e redes sociais a financeiro, jurídico, vendas e
  atendimento. Cada um tem foto, ficha própria e lembra o que você anotou. Você
  também cria um do zero. Uma automação pode ter até cinco agentes trabalhando
  juntos.
- **Dar agentes aos assistentes.** Um assistente usa até cinco agentes, em ordem.
  Ele age como uma pessoa só, com o que todos sabem; quando dois discordam, vale o
  que vem primeiro.
- **Ligar o Gmail, a agenda e outras ferramentas.** Os agentes da área
  Integrações trabalham dentro das ferramentas que você já usa. O guia
  [Ligar outras ferramentas](docs/integracoes.md) mostra o caminho.
- **Dizer até onde o assistente vai.** Cada verificação de um assistente fica em
  "só avisar" ou "pode agir sozinho".
- **Contar sobre a empresa uma vez.** No primeiro uso de um espaço, o Agentfy
  pergunta o que a empresa faz, para quem vende e como fala. A IA passa a saber
  disso em todo trabalho, sem você repetir.
- **Guardar o que a IA deve saber.** Em [Conhecimento](docs/conhecimento.md) ficam
  os preços, as regras e os combinados de cada espaço. Em qualquer conversa, o
  botão "Guardar como conhecimento" resume o que foi dito, você revisa e guarda.
  Ao começar um trabalho, o Agentfy sugere sozinho o que pode ser útil.
- **Ter logos e imagens à mão.** Em [Mídias](docs/midias.md) ficam os logos, os
  prints e as fotos, com uma frase que diz para que serve cada um. O botão
  "Anexar" traz conhecimento, mídias e arquivos do computador para a conversa.
- **Perguntar aos seus arquivos.** A aba "Perguntar" procura no que está guardado
  e mostra de onde veio cada trecho. Com o [Acervo](docs/acervo.md) ligado, a
  resposta vem escrita. O Acervo usa o Gemini File Search, com uma chave do
  Google que você cadastra, e ainda não foi testado com uma conta real.
- **Rever o que foi aprendido.** Toda semana a IA anota o que aprendeu no trabalho.
  Você revisa e decide o que vira conhecimento.
- **Agendar.** Uma automação roda na hora marcada, uma vez ou com repetição,
  enquanto o Agentfy estiver ligado.
- **Separar por cliente ou empresa.** Cada espaço tem a sua pasta e as suas
  pessoas. Você escolhe o espaço no alto da tela e trabalha dentro dele. A opção
  "Todos os espaços" serve para ver tudo de uma vez; para criar ou mexer, escolha
  um espaço.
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
   ou da empresa.
4. Escolha o espaço no alto da tela.
5. Na **Visão Geral**, escreva o pedido e clique em **Enviar**. Ele abre uma
   conversa com a IA. Para os outros jeitos de trabalhar, use o botão **Novo**.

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

## Ensinar os agentes

Uma habilidade ensina o agente a fazer um tipo de trabalho. Oito já vêm prontas, e você
acrescenta outras em **Configurações › Habilidades**. Veja o
[guia de habilidades](docs/habilidades.md).

## Onde ficam os seus dados

Usuários, conversas, automações, anexos e configurações ficam em `~/.agentfy/`,
na máquina onde o Agentfy roda. A variável `AGENTFY_HOME` troca essa pasta. Os arquivos dos
espaços continuam nas pastas que você escolheu.

O texto dos pedidos e os arquivos que o agente lê seguem para o programa de IA que
você usa, conforme as regras dele.

O Agentfy não faz cópia de segurança sozinho. Encerre o servidor e copie a pasta
inteira, inclusive `keys/vault.key`, que abre as credenciais guardadas. O passo a
passo e a lista do que há em cada pasta estão em
[Onde ficam os arquivos](docs/arquivos.md#fazer-uma-cópia-de-segurança).

## Para quem é técnico

Nada desta parte é necessário para usar o Agentfy no dia a dia. Tudo o que está
aqui também pode ser feito pelas telas.

### Pelo terminal

```bash
agentfy spaces create --name "Padaria" --path /srv/clientes/padaria
agentfy spaces list
agentfy chat create --space <id> --message "Me ajude a responder este cliente"
agentfy projects create --space <id> --name "Cardápio de verão"
agentfy assistants create --space <id> --name "Vigia do estoque" --check "Avise quando a farinha estiver acabando"
agentfy automations create --space <id> --text "Resuma as vendas de dezembro" --run
```

Todo comando aceita `--help` e `--json`. O [guia de comandos](docs/comandos.md) mostra
os mais usados e os [códigos de saída](docs/comandos.md#códigos-de-saída), para scripts.

### Ligar a outros programas de IA

O Agentfy tem um servidor MCP, a ligação que deixa outro programa de IA consultar
e criar conversas, projetos, assistentes e automações. Para um programa na mesma
máquina, acrescente à configuração dele:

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
