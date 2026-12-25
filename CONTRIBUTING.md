# Como contribuir

O código do Agentfy é fechado. Este repositório recebe os relatos de problema,
os pedidos e as contribuições: agentes prontos, tipos de artefato e habilidades.

## Relatar um problema ou fazer um pedido

Abra uma [issue](https://github.com/promovaweb/agentfy/issues/new/choose) e
escolha o formulário:

- **Problema**, quando algo não funcionou. Informe a versão, o sistema, o que
  você fez e o que apareceu. O resultado de `agentfy doctor` ajuda.
- **Pedido**, para uma melhoria. Conte a situação em que você precisou dela.

Antes de enviar, confira se o texto e as imagens não mostram senhas, chaves de
acesso ou dados de clientes. Dúvidas de uso vão para o
[Discord da Promovaweb](https://promovaweb.com/discord).

## Melhorar uma habilidade

As habilidades ficam em [`skills/`](skills/), uma pasta por habilidade, com o
texto em `SKILL.md`. Para propor uma mudança por *pull request*:

1. Faça um *fork* deste repositório e crie um *branch*.
2. Edite o `SKILL.md` da habilidade. Mantenha o cabeçalho com `name` e
   `description` e escreva em português.
3. Cite só comandos que existem. Confira cada um com `agentfy <comando> --help`.
4. Teste: instale a sua versão num espaço de teste, com
   `agentfy skills install <seu-usuário>/agentfy --space <id>`, e peça ao
   agente uma automação que use a habilidade.
5. Abra o *pull request* dizendo o que o agente fazia antes, o que passa a fazer
   e como você testou.

Uma habilidade é instrução para um agente que trabalha com os arquivos de quem a
instala. Por isso toda mudança é lida pela equipe da Promovaweb antes de entrar,
e não são aceitos textos que mandem o agente enviar dados para fora, apagar
arquivos fora da automação ou ignorar as regras de segurança.

Ao enviar uma contribuição para `skills/`, você concorda em publicá-la sob a
[licença MIT](skills/LICENSE) dessa pasta.

## Antes do primeiro pull request

Um *pull request* é um pedido para juntar a sua mudança a este repositório. Você
trabalha numa cópia sua, e nada muda aqui até a equipe aceitar. Se nunca fez um, siga
estes passos no site do GitHub, sem instalar nada além do Agentfy:

1. Entre na sua conta do GitHub e abra este repositório.
2. Clique em **Fork** e depois em **Create fork**. A cópia fica na sua conta.
3. Na sua cópia, abra a pasta certa: `agents-template/` para um agente ou
   `artifacts-template/` para um tipo de artefato.
4. Clique em **Add file › Create new file**. No nome, escreva o caminho com barras,
   como `agents-template/content/revisor-de-cardapio/meta.json`. O GitHub cria as
   pastas. Para mudar um arquivo que já existe, abra-o e clique no lápis.
5. Clique em **Commit changes** e escolha criar um *branch* novo. Coloque os outros
   arquivos nesse mesmo *branch*.
6. Clique em **Contribute › Open pull request**. Conte para que serve o que você
   enviou e como testou.

Envie um agente ou um tipo por *pull request*. Não mexa no `index.json`: a equipe
o gera depois de aceitar a mudança.

## Enviar ou atualizar um agente

Cada agente é uma pasta com três arquivos:

```text
agents-template/
└── content/                      a área
    └── revisor-de-cardapio/      o nome da pasta do agente
        ├── meta.json             o que aparece no catálogo
        ├── agent.json            a ficha
        └── avatar.svg            a foto de rosto em pixel art (até 8 KB)
```

As 20 áreas aceitas são: `content` (Conteúdo), `marketing` (Marketing),
`support` (Atendimento), `sales` (Vendas), `sites` (Sites), `reports`
(Relatórios), `admin` (Administrativo), `code` (Programação), `social` (Redes
sociais), `video` (Vídeo e áudio), `design` (Imagens e design), `finance`
(Financeiro e contabilidade), `legal` (Jurídico), `people` (Pessoas e RH),
`product` (Produto), `success` (Sucesso do cliente), `management` (Gestão e
negócios), `mentors` (Mentores), `tools` (Formatadores e analisadores) e
`integrations` (Integrações). No nome da pasta do agente, use só letras
minúsculas sem acento, números e hífens.

### O cartão do catálogo: meta.json

```json
{
  "id": "content/revisor-de-cardapio",
  "slug": "revisor-de-cardapio",
  "area": "content",
  "title": "Revisor de cardápio",
  "summary": "Confere nomes, preços e textos do cardápio antes da impressão.",
  "icon": "check-check",
  "tone": "green",
  "highlights": ["Confere preço por preço", "Não muda valores sozinho"],
  "version": "1.0.0",
  "minAgentfyVersion": "0.12.0",
  "author": "Seu nome"
}
```

| Campo | O que escrever |
| --- | --- |
| `id` | a área, uma barra e o nome da pasta |
| `slug` | o nome da pasta |
| `area` | a mesma área da pasta |
| `title` | o nome da função, como aparece na lista |
| `summary` | uma frase com o que ele faz |
| `icon` | o desenho do cartão; escolha na lista abaixo |
| `tone` | a cor: `teal`, `violet`, `amber`, `rose`, `blue`, `green`, `orange` ou `slate` |
| `highlights` | dois ou três pontos fortes, bem curtos |
| `version` | `1.0.0` no primeiro envio |
| `minAgentfyVersion` | a versão do Agentfy em que você testou |
| `author` | o seu nome ou o da sua empresa |

Ícones aceitos: `bar-chart`, `book-open`, `briefcase`, `calendar`, `check-check`, `clapperboard`,
`clipboard`, `clipboard-check`, `code`, `compass`, `contact`, `file-text`,
`folder-kanban`, `gauge`, `gift`, `handshake`, `headset`, `languages`, `life-buoy`,
`mail`, `megaphone`, `message`, `mic`, `newspaper`, `notebook`, `palette`, `pen-tool`,
`quote`, `scale`, `search`, `server`, `shield-check`, `sparkles`, `table`, `target`,
`user-search`, `users`, `wallet` e `workflow`.

### A ficha: agent.json

O caminho mais fácil é montar o agente na tela, testar numa automação e baixar a ficha em
**Ficha › Zona de cuidado**. Pelo terminal, `agentfy agents export <agente>` faz o
mesmo. Depois, confira o arquivo e tire o que for só seu: nomes de clientes, pastas e
endereços.

```json
{
  "$schema": "https://promovaweb.com/schemas/agentfy/collaborator-1.json",
  "format": "agentfy.collaborator/1",
  "collaborator": {
    "name": "Revisor de cardápio",
    "role": "Revisa cardápios antes de imprimir ou publicar.",
    "department": "content",
    "icon": "check-check",
    "tone": "green",
    "program": "claude-code",
    "intelligence": "balanced",
    "effort": "normal",
    "maxMinutes": 30,
    "maxConcurrent": 1,
    "remembers": true,
    "tools": [],
    "body": "Você revisa cardápios. Compare cada prato com a tabela de preços do espaço, corrija a ortografia e entregue uma lista com tudo o que mudou.",
    "profile": {
      "identity": {
        "tagline": "Confere o cardápio prato por prato.",
        "language": "pt-BR"
      },
      "style": {
        "tone": "neutral",
        "responseLength": "short",
        "deliveryFormat": "list"
      },
      "instructions": {
        "alwaysDo": ["Conferir cada preço com a tabela do espaço."],
        "neverDo": ["Mudar um preço sem perguntar."],
        "starters": ["Revise o cardápio de verão"],
        "examples": [
          {
            "request": "Confira o preço da moqueca.",
            "response": "O cardápio diz R$ 68 e a tabela diz R$ 72. Qual dos dois vale?"
          }
        ]
      },
      "authority": {
        "level": "ask_important",
        "filesRead": "allow",
        "filesCreate": "allow",
        "filesEdit": "ask",
        "filesDelete": "deny",
        "runCommands": "deny",
        "saveVersions": "ask",
        "useInternet": "deny",
        "sendExternalMessages": "deny",
        "spendCredits": "deny",
        "allowedFolders": [],
        "blockedFolders": ["financeiro/"],
        "maxAttempts": 3,
        "onError": "ask_help"
      },
      "delivery": {
        "checklist": ["Todos os preços conferidos", "Ortografia revisada"]
      },
      "memory": {
        "neverStore": ["Senhas e dados de clientes"]
      }
    }
  }
}
```

| Campo                         | Para que serve                                                                                                                      |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `name`, `role`                | nome e função com que o agente entra na equipe                                                                                      |
| `department`, `icon`, `tone`  | os mesmos `area`, `icon` e `tone` do `meta.json`                                                                                    |
| `program`                     | o programa de IA: `claude-code`, `codex`, `opencode` ou `antigravity`. Se faltar na máquina de quem contrata, entra outro instalado |
| `intelligence`                | `fast`, `balanced` ou `capable`                                                                                                     |
| `effort`                      | o capricho; `normal` serve para quase tudo                                                                                          |
| `maxMinutes`, `maxConcurrent` | tempo máximo por automação e quantas faz ao mesmo tempo                                                                             |
| `remembers`                   | se guarda anotações de uma automação para outra                                                                                     |
| `tools`                       | habilidades e conexões que ele usa; deixe vazio se não precisar                                                                     |
| `body`                        | a descrição do cargo, escrita como para uma pessoa nova na empresa                                                                  |
| `identity`, `style`           | apresentação, idioma e jeito de responder                                                                                           |
| `instructions`                | o que sempre faz, o que nunca faz, frases de início e exemplos                                                                      |
| `authority`                   | o que ele pode fazer: `allow` libera, `ask` pergunta antes e `deny` proíbe                                                          |
| `delivery`, `memory`          | a conferência antes de entregar e o que nunca guarda                                                                                |

Peça só o acesso de que o trabalho precisa. Um revisor de textos, por exemplo, não
precisa rodar comandos nem mandar mensagens para fora.

### A foto: avatar.svg

Cada agente traz uma foto de rosto em pixel art (`avatar.svg`), pensada para
aparecer recortada em círculo na equipe e no catálogo.

Para gerar a foto padrão de um agente novo a partir do `id` dele, rode:

```bash
bun run agent:avatars --only content/revisor-de-cardapio
```

Você também pode enviar o seu próprio `avatar.svg`, desde que siga as mesmas
regras de segurança:

- até **8 KB** (8.192 bytes);
- apenas elementos `<svg>`, `<rect>` e `<title>`, com `xmlns="http://www.w3.org/2000/svg"` e `viewBox` quadrado (como `0 0 20 20`);
- sem `<script>`, sem `<style>`, sem links (`<a>`, `href`, `xlink:href`), sem fontes, sem imagens embutidas (`<image>`, `data:`), sem atributos `on*` e sem diretivas XML (`<!DOCTYPE`, `<!ENTITY`);
- rosto centralizado para ficar bem enquadrado no recorte circular, com fundo colorido.

### Atualizar um agente

1. Mude os arquivos na pasta que já existe, sem trocar o nome dela.
2. Suba o `version` no `meta.json`: `1.0.1` para um acerto pequeno, `1.1.0` para
   algo novo e `2.0.0` quando ele passa a trabalhar de outro jeito.
3. Conte no *pull request* o que mudou.

Sem subir a versão, quem já contratou não recebe o aviso. Com ela, a pessoa vê o que
mudou e decide se atualiza.

## Enviar ou atualizar um tipo de artefato

Um tipo de artefato ensina os agentes a montar um formato de página. É uma pasta com
quatro arquivos:

```text
artifacts-template/
└── cardapio/              o nome da pasta do tipo
    ├── artifact.json      o que aparece na galeria
    ├── INSTRUCTIONS.md    o que o agente deve fazer
    ├── template.html      a página para o agente preencher
    └── preview.html       a mesma página com dados de exemplo
```

### O cartão da galeria: artifact.json

```json
{
  "id": "cardapio",
  "title": "Cardápio",
  "description": "Pratos por seção, com descrição e preço.",
  "icon": "table",
  "category": "see",
  "version": "1.0.0",
  "minAgentfyVersion": "0.12.0",
  "author": "Seu nome",
  "runtimeFiles": ["tokens.css", "tailwind.js"]
}
```

| Campo | O que escrever |
| --- | --- |
| `id` | o nome da pasta |
| `title`, `description` | o nome do tipo e uma frase com o que a página mostra |
| `icon` | um destes: `file-text`, `bar-chart`, `columns-2`, `presentation`, `check-square`, `calculator`, `images`, `mail`, `share-2`, `book-open`, `printer`, `layout-grid`, `table`, `clock`, `calendar`, `monitor` |
| `category` | para que serve: `read` (ler), `see` (ver), `show` (mostrar) ou `check` (conferir) |
| `version`, `minAgentfyVersion`, `author` | como no agente |
| `runtimeFiles` | os arquivos de apoio que a página usa |

Os arquivos de apoio já vêm com o Agentfy: `tokens.css` (cores e tema), `tailwind.js`
(classes de estilo), `agentfy.js`, `icons.js`, `charts.js`, `diagram.js`, `gallery.js`,
`lists.js`, `print.js`, `screens.js` e `social.js`. Na página, cada um é chamado por
`/artifact-runtime/` mais o nome.

### As instruções: INSTRUCTIONS.md

```markdown
# Cardápio

Separe os pratos por seção. Em cada um, mostre o nome, uma linha de descrição e
o preço alinhado à direita. Use só os preços que estão nos arquivos do espaço.
No celular, mantenha uma coluna.
```

### A página: template.html e preview.html

O `template.html` marca com chaves duplas o que o agente troca:

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Cardápio</title>
  <link rel="stylesheet" href="/artifact-runtime/tokens.css">
  <script src="/artifact-runtime/tailwind.js"></script>
</head>
<body class="bg-background text-foreground antialiased">
  <main class="mx-auto max-w-2xl space-y-6 px-6 py-8">
    <h1 class="text-2xl font-semibold">{{nome_da_casa}}</h1>
    <section class="space-y-2">
      <h2 class="text-lg font-semibold">{{secao}}</h2>
      <div class="flex justify-between gap-4 border-b border-border pb-2">
        <div>
          <p class="font-medium">{{prato}}</p>
          <p class="text-sm text-muted-foreground">{{descricao}}</p>
        </div>
        <p class="font-medium">{{preco}}</p>
      </div>
    </section>
  </main>
</body>
</html>
```

O `preview.html` é a mesma página já preenchida, com dados inventados e completos. É
ele que a pessoa vê antes de instalar. Imagens vão dentro do próprio arquivo, como
`data:` ou SVG. Use as classes de cor do exemplo, como `bg-background` e
`text-foreground`, para a página funcionar no tema claro e no escuro.

### Atualizar um tipo de artefato

Mude os arquivos na pasta que já existe, suba o `version` no `artifact.json` e conte
no *pull request* o que mudou. Se alterar o `template.html`, atualize também o
`preview.html`.

## Conferir antes de enviar

Baixe a sua cópia para o computador e rode, com a pasta que você criou:

```bash
agentfy catalog validate agents-template/content/revisor-de-cardapio
agentfy catalog validate artifacts-template/cardapio
```

`OK` quer dizer que passou. `INVALID` vem com a lista do que corrigir, arquivo por
arquivo. O comando não usa a internet nem mexe nos seus dados.

O GitHub roda a mesma conferência em cada *pull request*, e o resultado aparece na
página dele. Ela verifica:

- se a pasta tem só os arquivos previstos, dentro do tamanho: até 256 KB por arquivo de
  agente (`meta.json` e `agent.json`), até 8 KB para `avatar.svg` (apenas `svg`, `rect` e
  `title`), até 512 KB por arquivo de tipo de artefato e 1 MB na pasta toda;
- se os campos obrigatórios estão preenchidos, com valores aceitos, e se a versão tem
  três números;
- se a área e o nome batem com a pasta;
- se as páginas não chamam endereços externos e se os arquivos de apoio listados existem.

Se algo falhar, corrija no mesmo *branch*. A conferência roda de novo sozinha.

## O que não é aceito

- Página que chama endereço externo: imagem, fonte, link ou busca de dados.
- Arquivo de script próprio ou de terceiros. Um trecho curto dentro da página, para
  trocar de aba ou somar valores, pode, e é lido na revisão.
- Ficha que pede mais acesso do que o trabalho precisa.
- Texto que mande o agente enviar dados para fora, apagar arquivos fora da automação ou
  ignorar as regras de segurança.
- Conteúdo copiado sem licença, marca de outra empresa ou dado real de cliente.
- Senha, chave de acesso ou endereço particular.

A conferência automática pega parte disso. O resto é lido pela equipe da Promovaweb
antes de entrar.

## Licença das contribuições

Ao enviar um agente ou um tipo de artefato, você concorda em publicá-lo sob a licença
MIT da pasta: [agentes](agents-template/LICENSE) e
[tipos de artefato](artifacts-template/LICENSE). Envie só o que você escreveu ou tem o
direito de publicar.
