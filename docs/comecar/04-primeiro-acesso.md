# Fazer o primeiro acesso e criar a conta de dono

Com o Agentfy ligado no terminal, agora você abre o aplicativo no navegador,
cria a sua conta de dono e confirma que está no Modo Fácil. No fim desta
página você estará dentro da Visão Geral, pronto para configurar a IA e o
primeiro espaço.

## Antes de começar

- O Agentfy precisa estar ligado com `agentfy serve` (ou como serviço). Se
  ainda não instalou, siga [Instalar o Agentfy no seu computador](03-instalar.md).
- Tenha à vista a janela do terminal onde apareceu o **código de
  instalação**.

## Passos

1. **Abra o endereço no navegador.** Digite `http://127.0.0.1:4460` na barra
   de endereços. Se você instalou no Windows pelo WSL, abra
   `http://localhost:4460` no navegador do próprio Windows.
2. **Acompanhe o preparo inicial.** Na primeira vez, a tela **Criar o
   primeiro usuário** mostra no alto três passos automáticos: **Preparar a
   pasta**, **Criar o banco** e **Deixar tudo em dia**. Quando terminarem,
   preencha o cadastro logo abaixo.

   <!-- imagem: tela Criar o primeiro usuário com os campos Código de instalação, Seu nome, Nome de usuário, Senha e Repetir a senha -->

3. **Digite o código de instalação.** No campo **Código de instalação**,
   copie as letras e números mostrados no terminal onde o servidor foi
   aberto.
4. **Preencha seus dados.** Informe **Seu nome** (como a equipe chama você)
   e escolha um **Nome de usuário** (até 64 letras sem acento, números,
   ponto, hífen ou sublinhado).
5. **Crie uma senha forte.** Preencha **Senha** e **Repetir a senha** com
   pelo menos 10 caracteres. Uma frase curta fácil de lembrar funciona bem.
6. **Clique em "Criar conta e entrar".** Essa primeira conta nasce com o
   papel de **Dono**, que pode gerenciar tudo na instalação.
7. **Confira o modo no alto da tela.** Toda conta nova começa no **Modo
   Fácil**, que mostra só o básico com bons padrões. Se quiser conferir,
   olhe o seletor **Modo do sistema** na barra superior: a opção **Fácil**
   já vem marcada. Mantenha assim enquanto conhece o sistema.

<!-- imagem: barra superior da Visão Geral destacando o seletor Modo do sistema em Fácil -->

## Deu certo quando

O navegador abre a **Visão Geral** com a saudação e o seu nome. No menu
esquerdo aparecem os grupos **Jeitos de trabalhar**, **Equipe**, **O que
foi produzido** e **Acompanhar**.

## Se não funcionou

- **O navegador diz que não conseguiu conectar:** confirme se a janela do
  terminal com `agentfy serve` ainda está aberta. Se fechou, abra o terminal
  e rode `agentfy serve` de novo.
- **"Esse código não confere":** copie o código exatamente como apareceu no
  terminal da última vez que o servidor subiu. Se você reiniciou o servidor,
  um novo código foi gerado.
- **O preparo inicial parou com erro:** leia o aviso na tela. Os motivos
  mais comuns são falta de permissão na pasta ou disco cheio. Depois de
  corrigir, clique em **Tentar de novo**. Veja mais em
  [Solução de problemas](../ajuda/solucao-de-problemas.md).

## Próximo passo

- Confira se o seu programa de IA já foi reconhecido em
  [Ligar os Programas de IA](05-ligar-as-ias.md).
- Para entender o que muda entre Fácil e Avançado, leia
  [Modo Fácil e Modo Avançado](../conceitos/modo-facil-e-avancado.md).
