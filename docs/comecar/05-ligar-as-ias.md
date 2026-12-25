# Ligar os Programas de IA que você usa

O Agentfy não é uma IA própria. Ele trabalha abrindo os programas de IA
instalados na sua máquina, como o Claude Code ou o Codex. Nesta página você
confere quais programas o Agentfy já encontrou e sabe o que fazer se nenhum
aparecer.

## Antes de começar

- Você já entrou no Agentfy com a sua conta de dono. Veja
  [Fazer o primeiro acesso](04-primeiro-acesso.md).
- Você tem pelo menos um programa de IA instalado e conectado à sua conta
  no computador onde o Agentfy roda: Claude Code, Codex, OpenCode ou
  Antigravity CLI.

## Passos

1. **Verifique na Visão Geral se há aviso.** Se nenhum programa de IA for
   encontrado, a caixa de pedido da **Visão Geral** mostra o aviso: "Nenhum
   programa de IA está instalado neste computador" e o botão **Instalar um
   programa**.
2. **Troque temporariamente para o Modo Avançado.** A tela **Programas de
   IA** fica escondida no Modo Fácil. No seletor **Modo do sistema** no alto
   da tela, escolha **Avançado**.
3. **Abra a lista de programas.** Clique em **Configurações** no rodapé do
   menu lateral. Depois, no grupo **Agentes e programas**, clique em
   **Programas de IA**.

   <!-- imagem: tela Configurações › Programas de IA mostrando os quatro programas prontos e o estado Pronto para usar ou Não encontrado neste servidor -->

4. **Confira o estado de cada programa.** Os quatro programas prontos
   (Claude Code, Codex, OpenCode e Antigravity CLI) aparecem na lista. Quem
   está pronto para trabalhar mostra **Pronto para usar**. Quem ainda não
   está instalado mostra **Não encontrado neste servidor**.
5. **Se faltar instalar um programa de IA:** abra o terminal do computador
   onde o Agentfy roda, siga a instalação oficial do programa que você
   escolheu e entre na sua conta por lá. Se o Agentfy estiver rodando como
   serviço, rode `agentfy service install` de novo depois de instalar o
   programa, para o serviço reconhecer o novo caminho.
6. **Se você usa outro programa fora dos quatro prontos:** clique em
   **Cadastrar outro programa**, informe o **Nome** e o **Comando para
   abrir** (sem escrever senha nem chave de acesso ali) e clique em
   **Cadastrar programa**.
7. **Volte para o Modo Fácil.** Clique em **Voltar ao trabalho** no menu de
   Configurações e selecione **Fácil** novamente no alto da tela.

## Deu certo quando

Pelo menos um programa aparece como **Pronto para usar** em
**Configurações › Programas de IA** e a caixa de pedido na **Visão Geral** não mostra mais o
aviso de falta de programa de IA.

## Se não funcionou

- **Eu instalei o programa no computador, mas ele aparece como "Não
  encontrado neste servidor":** se você roda o Agentfy como serviço
  (`agentfy service install`), o serviço guarda a lista de pastas do momento
  em que foi instalado. Abra um terminal novo e rode
  `agentfy service install` outra vez.
- **No Windows, instalei o programa fora do WSL:** quando o Agentfy roda no
  WSL, o programa de IA também precisa estar instalado dentro do WSL, na
  mesma distribuição Linux.
- **O programa aparece pronto, mas falha ao responder:** abra o terminal
  do computador e teste o programa diretamente uma vez para confirmar se a
  sua assinatura e o seu login naquela IA estão ativos.

## Para quem é técnico

Você pode conferir os programas encontrados pelo terminal com
`agentfy doctor` ou listar o catálogo com `agentfy programs list`.

## Próximo passo

- Crie o espaço da sua empresa ou do seu primeiro cliente em
  [Criar o primeiro espaço e apresentar a empresa](06-primeiro-espaco.md).
