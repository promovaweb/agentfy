# Conferir o que você precisa antes de instalar

Antes de baixar o Agentfy, vale checar se o seu computador e a sua conta de
IA atendem ao básico. No fim desta página você sabe exatamente o que já tem
e o que precisa preparar antes de começar.

## O computador e o sistema

O Agentfy roda diretamente na sua máquina ou em um servidor seu, como um
servidor na StayCloud.

- **Linux:** funciona diretamente.
- **macOS:** funciona diretamente em Macs com chip Apple ou Intel.
- **Windows:** funciona dentro do WSL, um ambiente Linux oficial que roda
  junto com o Windows. Não existe mais instalador `.exe` nativo para Windows.

Não há um limite fixo de memória exigido pelo Agentfy. Deixe pelo menos
alguns gigabytes livres no disco para guardar o banco de dados, os anexos e
os arquivos dos seus espaços. Quando o disco fica abaixo de 1 GB livre, o
sistema avisa em **Configurações › Dados deste computador**.

## Pelo menos um Programa de IA

O Agentfy coordena o trabalho, mas quem pensa e escreve é um programa de IA
instalado no mesmo computador. Você precisa ter pelo menos um destes
instalado e com a sua conta conectada:

- **Claude Code** (da Anthropic)
- **Codex** (da OpenAI)
- **OpenCode**
- **Antigravity CLI**

Esses programas costumam exigir uma assinatura paga ou créditos do próprio
fornecedor. Os planos e valores mudam com o tempo. Confira os preços atuais
no site da empresa do programa que você escolher.

Sem nenhum programa de IA instalado, o Agentfy até abre no navegador para
você cadastrar espaços e pessoas. Porém, nenhum agente consegue trabalhar.

## O Herdr Core

O Herdr Core é o programa que abre e controla os bastidores onde os agentes
trabalham. Você não precisa baixar nada antes. Durante a instalação do
Agentfy, um único comando instala e liga o Herdr Core para você.

## O que é opcional

Você pode começar sem nada disso e ligar depois, quando sentir necessidade:

- **Git:** serve para guardar o histórico de versões dos arquivos de cada
  espaço. Se você não sabe o que é Git, pode pular.
- **Conta do Google no Google AI Studio (Acervo):** serve se você quiser que
  a IA leia centenas de PDFs e planilhas no Google e escreva respostas com
  fontes. O Google tem um nível gratuito para teste e cobrança por uso para
  material da empresa. Confira os valores atuais no site do Google. Sem o
  Acervo, a busca local no Conhecimento já funciona de graça e sem internet.
- **Tailscale:** serve para abrir o Agentfy pelo celular ou de outro
  computador com endereço seguro.
- **Composio:** serve para ligar os agentes da área Integrações ao Gmail,
  Google Agenda, Notion, Instagram e outras ferramentas. Confira os planos
  no site do Composio.

## Deu certo quando

Você sabe em qual sistema vai instalar (Linux, macOS ou Windows com WSL) e
já tem pelo menos um programa de IA escolhido para conectar na máquina.

## Próximo passo

- Siga para [Instalar o Agentfy no seu computador](03-instalar.md).
- Se quiser detalhes técnicos de cada sistema, veja o
  [guia completo de instalação](../install.md).
