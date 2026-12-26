# Perguntas comuns sobre o Agentfy

Dúvidas reais de quem está começando a usar o Agentfy, agrupadas por
assunto. Se você procura o conserto para um erro específico, veja
[Solução de problemas](solucao-de-problemas.md).

## Começar, sistema e custos

### 1. O Agentfy substitui a minha assinatura do ChatGPT ou do Claude?

Não. O Agentfy organiza o seu trabalho, mas quem pensa e escreve é um
programa de IA instalado no seu computador (como Claude Code, Codex,
OpenCode ou Antigravity CLI). Você continua precisando da conta ou dos
créditos no fornecedor do programa de IA que escolher.

### 2. Quanto custa usar o Agentfy?

O Agentfy é distribuído pela Promovaweb para instalação no seu computador ou
servidor. Porém, os programas de IA que fazem o trabalho (como Claude Code
ou Codex) e serviços opcionais (como o Acervo no Google, o Composio ou um
servidor na StayCloud) podem ter custos próprios. Confira os valores atuais
no site de cada fornecedor.

### 3. Funciona no Windows?

Sim, dentro do WSL (um ambiente Linux oficial que roda junto com o Windows).
Você instala o Agentfy e o programa de IA dentro do WSL e abre o endereço
`http://localhost:4460` no navegador normal do Windows. Não existe mais
instalador `.exe` nativo para Windows.

### 4. Preciso deixar o computador ligado o tempo todo?

Só se você quiser que **Assistentes** e **Automações agendadas** rodem
enquanto você está fora, ou que a equipe acesse o sistema a qualquer hora.
Se você precisa que ele fique sempre disponível, instale o Agentfy num
servidor na nuvem, como na StayCloud.

### 5. Posso usar o Agentfy no celular?

Sim. A interface se adapta à tela do celular, com os menus recolhidos numa
gaveta. Para abrir fora da sua máquina com segurança, configure o acesso
pelo Tailscale seguindo
[Acessar pelo celular ou de outro computador](../comecar/09-acessar-de-outro-lugar.md).

### 6. Preciso saber usar o terminal para trabalhar no Agentfy?

No dia a dia, não. Depois que o Agentfy está instalado e ligado, tudo pode
ser feito pelo navegador. O terminal entra apenas na instalação inicial, na
configuração do serviço, no acesso externo com Tailscale e na cópia de
segurança dos arquivos.

### 7. O que é o Herdr e por que o Agentfy pede para instalá-lo?

O Herdr Core é o programa que abre e controla os bastidores onde os agentes
de IA trabalham. Sem o Herdr, você até abre as telas e cria cadastros, mas
nenhum agente consegue executar pedidos. O próprio Agentfy instala o Herdr
com `agentfy herdr install` ou pela tela **Configurações › Instalação**.

## Espaços, equipe e modos

### 8. Qual é a diferença entre Espaço e Projeto?

O **Espaço** representa um cliente, uma empresa ou uma área grande, com
pasta própria no computador e controle de quem pode acessar. O **Projeto**
fica dentro de um espaço e reúne conversas, arquivos e agentes de um assunto
que dura, como uma campanha ou um cardápio novo.

### 9. Por que "Todos os espaços" não deixa criar nada?

A opção **Todos os espaços** traz o aviso **Só para ver** de propósito. Ela
serve para acompanhar tudo em um lugar só sem correr o perigo de criar uma
conversa ou alterar um arquivo no cliente errado. Para criar ou editar,
escolha um espaço no seletor do alto ou abra um item da lista.

### 10. Como adiciono outras pessoas da minha equipe?

Se você é **Dono** ou **Administrador**, abra **Configurações › Convidar
pessoa**, escolha o papel e clique em **Gerar link**. Envie o link para a
pessoa criar o próprio acesso. Se o papel dela for **Membro**, libere os
espaços dela em **Configurações › Lista de espaços**.

### 11. Qual é a diferença entre Dono, Administrador e Membro?

O **Dono** faz tudo, inclusive cuidar da instalação, do Herdr e de outros
donos. O **Administrador** gerencia pessoas, convites, espaços, aparência e
padrões do Modo Fácil, sem mexer na instalação nem em donos. O **Membro**
trabalha apenas nos espaços em que foi incluído e troca a própria senha.

### 12. Esqueci a senha. Como recupero o acesso?

Um **Dono** ou **Administrador** abre **Configurações › Usuários** e usa
**Gerar link de redefinição de senha** na linha do seu nome. O link vale uma
única vez, por 24 horas.

### 13. O Modo Avançado dá mais permissões para um Membro?

Não. O modo muda apenas quanto aparece na tela. Quem controla o que cada
pessoa pode alterar é o papel dela (Dono, Administrador ou Membro).

### 14. Posso trocar o nome e o logo do Agentfy pelos da minha empresa?

Sim. Donos e administradores abrem **Configurações › Aparência** para trocar
o nome, o logo (PNG ou JPEG de até 1 MiB), o ícone e as cores da instalação.

## Jeitos de trabalhar e agentes

### 15. Devo começar pelo Chat, Projeto, Assistente ou Automação?

Na dúvida, comece pelo **Chat**. Ele funciona como uma conversa livre com a
IA. Se o assunto crescer, você pode levar a conversa para um **Projeto** ou
transformá-la em uma **Automação**. Veja a comparação completa em
[Agentes, assistentes e automações](../conceitos/agentes-assistentes-automacoes.md).

### 16. Qual é a diferença entre Agente e Programa de IA?

O **Programa de IA** é o motor instalado na máquina (Claude Code, Codex,
OpenCode ou Antigravity CLI). O **Agente** é a pessoa virtual da sua equipe,
com foto, cargo, regras e ficha própria, que usa um desses programas para
fazer o trabalho.

### 17. Um Assistente pode sair mudando ou apagando coisas sozinho?

Não por padrão. Toda verificação de um assistente começa em **Só avisar**.
Você só libera **Pode agir sozinho** se quiser, uma por uma, confirmando na
tela. Mesmo assim, lembre que "Só avisar" é uma orientação firme à IA, não
uma trava absoluta do sistema.

### 18. Posso colocar mais de um agente no mesmo trabalho?

Sim. Uma **Automação** pode ter até cinco agentes trabalhando juntos. Um
**Assistente** também pode usar até cinco agentes em ordem de peso: quando
dois discordam, vale o que vem primeiro na lista.

### 19. O que acontece quando um agente faz uma pergunta no meio do trabalho?

O trabalho pausa no estado **Com pergunta** e aparece no cartão **Precisam de
você** na **Visão Geral** (além do sino no topo). Você abre, lê a pergunta,
responde na própria tela e o agente continua de onde parou.

### 20. O que significa o estado "Para revisar" numa automação?

Quando o agente termina uma automação, ela vai para **Para revisar**. Você
confere o que ele entregou e escolhe entre **Concluir**, **Pedir ajuste** ou
**Voltar para a fila**.

### 21. Onde vejo os relatórios e apresentações que a IA cria?

Quando você pede um formato de resultado (como relatório, tabela ou
apresentação), o resultado aparece na própria página da automação e também
em **Artefatos**, no menu lateral. Você pode baixar, ver versões anteriores
ou abrir em tela cheia.

### 22. O que são Habilidades?

Uma **Habilidade** é um texto de instruções que ensina o agente a executar
um tipo específico de trabalho. Oito habilidades do sistema já vêm prontas.
Donos e administradores podem acrescentar outras no gerenciador do espaço
(seção **Habilidades**) ou em **Configurações › Habilidades** para todos os
espaços.

### 23. Posso ligar o Agentfy ao meu Gmail, Google Agenda ou Instagram?

Sim, usando os agentes da área **Integrações** junto com o **Composio**. A
ligação fica em **Configurações › Conexões** (ou na seção **Conexões** do
gerenciador de um espaço) e usa o Claude Code. Veja o passo a passo em
[Ligar o Gmail, a agenda e outras ferramentas](../integracoes.md).

## Conhecimento, Mídias e Acervo

### 24. O que é o "Sobre a empresa" e a IA lê isso sempre?

É um texto curto onde você conta o que o negócio faz, para quem vende, como
fala e o que a IA nunca deve dizer. Ele fica fixo no alto de
**Conhecimento** com a marca **A IA sempre lê** e entra em toda conversa,
projeto, assistente e automação daquele espaço. Você pode editar ou apagar
quando quiser.

### 25. Qual é a diferença entre Conhecimento, Mídias e Acervo?

**Conhecimento** guarda textos organizados sobre regras, preços e
combinados. **Mídias** guarda logos, prints, fotos, PDFs, vídeos e áudios
com uma frase explicando para que servem. **Acervo** é uma busca opcional
no Google para fazer perguntas sobre dezenas ou centenas de arquivos. Veja
mais em [Conhecimento, Acervo e Mídias](../conceitos/conhecimento-acervo-midias.md).

### 26. Posso transformar uma conversa boa em Conhecimento?

Sim. Dentro de qualquer conversa, projeto, assistente, automação ou
artefato, clique em **Guardar como conhecimento**. A IA prepara um rascunho
organizado com resumo e conteúdo. Você revisa e salva só quando concordar.

### 27. A IA lê tudo o que está em Conhecimento em toda conversa?

Não tudo de uma vez. Ela lê sempre o que está marcado como **A IA sempre
lê** (como o **Sobre a empresa**) e sugere sozinha até cinco itens que
combinam com o seu pedido. Você também escolhe à mão o que enviar pelo botão
**Anexar**.

### 28. Preciso pagar o Google para perguntar aos meus arquivos?

Não para começar. Com o **Acervo** desligado, a aba **Perguntar** dentro de
**Conhecimento** faz busca local no seu computador, sem internet e sem conta
do Google, mostrando os trechos encontrados. O Google só entra se você ligar
o **Acervo** para receber respostas escritas sobre arquivos grandes.

### 29. Posso enviar documentos confidenciais para o Acervo numa conta gratuita do Google?

Não faça isso. Numa conta do Google sem cobrança ativa, o Google usa o
conteúdo enviado para melhorar os produtos dele e pessoas podem ler. Para
material da empresa, ative a cobrança no Google AI Studio antes de enviar
arquivos. Confira os preços atuais no site do Google.

### 30. Que tipos de arquivo o Acervo e a biblioteca Mídias aceitam?

**Mídias** aceita PNG, JPEG, WebP, GIF, SVG, PDF, MP4, WebM, MP3 e WAV. O
**Acervo** aceita documentos de até 100 MB (como PDF, planilhas e textos),
com limite de 1.000 arquivos por espaço. Áudio, vídeo e imagens de Mídias
não vão para o Acervo.

## Dados, segurança e atualizações

### 31. Onde ficam os meus dados? Eles vão para a Promovaweb?

Não vão para a Promovaweb. Tudo fica guardado na pasta `~/.agentfy/` e nas
pastas dos seus espaços, na máquina onde o Agentfy roda. Apenas o texto dos
pedidos e arquivos lidos segue para o programa de IA que você usa (e para o
Google ou Composio, se você ligar esses recursos). Veja
[Onde ficam seus dados](../conceitos/onde-ficam-seus-dados.md).

### 32. O Agentfy faz cópia de segurança sozinho?

Não. Antes de atualizar de versão ele faz uma cópia apenas do banco de
dados no mesmo disco. Para proteger todo o seu trabalho, faça cópias
periódicas da pasta `~/.agentfy/` inteira (incluindo `keys/vault.key`) e das
pastas dos espaços para outro disco. Veja
[Atualizar e fazer cópia de segurança](../comecar/10-atualizar-e-copia-de-seguranca.md).

### 33. Posso atualizar o Agentfy sem interromper os agentes?

Sim. Quando você clica em **Atualizar agora** na barra lateral ou em
**Configurações › Atualizações**, as automações em andamento continuam
rodando no Herdr durante a troca. A interface fica fora do ar por alguns
segundos enquanto reinicia.

### 34. E se uma versão nova der problema depois da atualização?

Se a versão nova não conseguir abrir, a versão anterior volta sozinha. Você
também pode voltar manualmente em **Configurações › Atualizações**, na seção
**Histórico**, clicando em **Voltar à versão anterior** (ou rodando
`agentfy update rollback` no terminal).
