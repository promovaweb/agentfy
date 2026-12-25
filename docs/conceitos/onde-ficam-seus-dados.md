# Saber onde ficam seus dados e o que sai do computador

Uma das razões para escolher o Agentfy é não entregar tudo a uma plataforma
de terceiros. Ainda assim, trabalhar com IA envolve enviar texto para os
programas de IA e, se você ligar recursos opcionais, para outros serviços.
Esta página explica com clareza o que fica na sua máquina e o que sai dela.

## O que fica sempre no seu computador (ou servidor)

O Agentfy não tem servidor central na nuvem da Promovaweb. Tudo o que o
aplicativo cria fica guardado onde ele roda:

- **Pasta de dados (`~/.agentfy/`):** guarda o banco de dados (usuários,
  espaços, conversas, projetos, assistentes, automações), os anexos, as
  **Coleções** da biblioteca, os artefatos, as **Mídias gerais**, o logo da
  sua marca e as credenciais cifradas.
- **Pastas dos espaços:** cada espaço usa a pasta que você escolheu no
  computador. Ali ficam os seus documentos, a pasta `conhecimento/`, as
  **Mídias do espaço**, os históricos das conversas, os projetos, os
  assistentes e as entregas das automações.

Você pode abrir, copiar e fazer cópia de segurança desses arquivos a
qualquer momento. Veja o mapa completo das pastas em
[Onde ficam os arquivos](../arquivos.md).

## Como senhas e chaves são guardadas

- As senhas dos usuários não ficam salvas em texto legível.
- Credenciais cadastradas no Agentfy (como a chave do Google para o Acervo)
  ficam cifradas com uma chave guardada em `~/.agentfy/keys/vault.key` e
  nunca voltam a aparecer na tela depois de salvas.

## O que sai da sua máquina (e quando)

Mesmo rodando localmente, algumas ações enviam dados para fora do seu
computador:

### 1. Programas de IA (sempre que um agente trabalha)

Quando você envia um pedido ou roda uma automação, o texto do pedido, o
**Sobre a empresa**, o **Conhecimento** escolhido e os arquivos que o agente
ler são enviados ao fornecedor do programa de IA que você está usando
(Anthropic no Claude Code, OpenAI no Codex, ou o provedor configurado no
OpenCode e no Antigravity CLI).

O tratamento desses dados segue as regras e o plano da conta que você
assinou com esse fornecedor.

### 2. Acervo no Google (somente se você ligar)

Por padrão, o **Acervo** vem desligado. Enquanto estiver desligado, a busca
na aba **Perguntar** roda só na sua máquina, sem internet.

Quando um dono ou administrador cadastra uma chave do Google, liga o Acervo
no espaço e aceita o aviso na tela:

- Os arquivos enviados ao Acervo saem da sua máquina e ficam guardados na
  **sua conta do Google**, até você apagá-los.
- Numa conta do Google **sem cobrança ativa**, o Google usa o conteúdo
  enviado para melhorar os produtos dele. Pessoas podem ler esse material.
  Não envie senhas, dados pessoais nem material confidencial numa conta
  gratuita.
- Com **cobrança ativa** no projeto da chave, o conteúdo não é usado para
  esse fim.
- Desligar o Acervo ou remover a chave **não apaga** os arquivos que já
  foram enviados ao Google. Para retirar tudo de lá, apague o repositório na
  tela do **Acervo** antes de remover a chave.

### 3. Conexões externas como Gmail e Agenda (somente se você ligar)

Os agentes da área **Integrações** usam o **Composio** como ponte para
Gmail, Google Agenda, Notion, Instagram e outras ferramentas. Nada disso vem
ligado.

Se você configurar o Composio e autorizar uma ferramenta, o Composio guarda
essa autorização e os dados que o agente lê ou envia passam por ele. Autorize
apenas o que vai usar.

### 4. Atualizações e catálogos

O Agentfy consulta a internet para verificar se há versão nova do programa e
para ler o catálogo público de agentes, tipos de artefato e habilidades.
Nessas consultas ele apenas lê informações públicas e não envia seus
arquivos nem suas conversas.

## Cópia de segurança e responsabilidade

Como os dados ficam na sua máquina (ou no seu servidor, como na StayCloud),
a cópia de segurança fica sob sua responsabilidade. O Agentfy não faz cópia
automática fora do computador. Veja o passo a passo em
[Atualizar e fazer cópia de segurança](../comecar/10-atualizar-e-copia-de-seguranca.md).

## Próximo passo

- Veja os detalhes técnicos de segurança em
  [Privacidade e segurança](../referencia/privacidade-e-seguranca.md).
- Entenda como guardar e proteger a cópia dos dados em
  [Onde ficam os arquivos](../arquivos.md).
