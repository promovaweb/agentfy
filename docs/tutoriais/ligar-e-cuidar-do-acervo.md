# Ligar o Acervo, enviar arquivos e conferir o que está no Google

Quando o seu espaço tem dezenas de PDFs, contratos ou manuais e você
quer receber respostas escritas com a fonte exata, o **Acervo** faz esse
papel. No fim destes passos, você terá a chave do Google guardada e
testada, o Acervo ligado num espaço, um arquivo enviado, conferido com o
Google e apagado com segurança.

O exemplo usa um escritório de contabilidade organizando manuais fiscais
em PDF para a equipe consultar.

> **Leia antes de começar:** o Acervo usa o serviço de busca de arquivos
> do Google. Os arquivos enviados **saem deste computador** e ficam
> guardados na sua conta do Google até você apagar. Em contas sem
> cobrança ativa, o Google pode usar o conteúdo para melhorar os
> produtos dele. O Google cobra pela leitura dos arquivos e pelas
> perguntas; confira os valores atuais no site do Google. Este recurso
> ainda não foi testado com uma conta real do Google.

## Antes de começar

- Você precisa ser dono ou administrador no Agentfy. Quem tem papel de
  membro não vê a página **Acervo** no menu.
- Tenha uma conta do Google para gerar a chave no
  [Google AI Studio](https://aistudio.google.com/apikey). Se for enviar
  material da empresa, ative a cobrança do projeto dessa chave.
- Separe um arquivo PDF ou de texto sem dados confidenciais para fazer o
  primeiro teste.

## Passo a passo

1. Selecione o espaço desejado no alto da tela e abra **Acervo** no menu
   lateral (no grupo **O que foi produzido**, logo abaixo de
   **Conhecimento**).

2. Na primeira vez sem chave, a página abre na aba **Configuração**, no
   bloco **Chave do Google**. Leia os três passos exibidos ali se ainda
   não gerou a chave no Google AI Studio.

3. A chave vale para todos os espaços. No Modo Avançado aparece o campo
   **Onde guardar esta chave**, com **Para todos os espaços** ou **Só
   para este espaço**.

4. Cole a chave no campo de senha e clique em **Guardar chave**. Por
   segurança, o valor fica cifrado e nunca volta a aparecer na tela.

5. Clique em **Testar chave** e espere a confirmação **Chave conferida
   com o Google.**

   <!-- imagem: aba Configuração do Acervo com Chave do Google guardada e botão Testar chave -->

6. No bloco **Acervo deste espaço**, leia o aviso de privacidade, marque
   **Li o aviso e entendo que os arquivos enviados ficam no Google** e
   clique em **Ligar o Acervo**.

7. Escolha se quer ligar **Manter o Conhecimento deste espaço no
   Acervo**. Quando ligado, todo item salvo ou alterado na pasta
   `conhecimento/` vai sozinho para o Google. Se algum item específico
   não puder sair da máquina, marque-o como **Não enviar** na página
   **Conhecimento**.

8. Abra a aba **Documentos**. Clique em **Enviar arquivos** no alto da
   página (ou arraste o arquivo de teste direto para a tabela).

9. Acompanhe o andamento na bandeja no canto inferior da tela. Quando
   terminar, o estado do documento na lista muda de **Na fila** ou
   **Enviando** para **Pronto**.

   <!-- imagem: aba Documentos do Acervo com a lista de arquivos, filtros e bandeja de envio -->

10. Clique em **Conferir com o Google**, no alto da página, para
    confirmar que a lista do Agentfy bate com o que está guardado na sua
    conta do Google.

11. Clique na linha do arquivo enviado para abrir o painel de detalhes à
    direita. Ali aparecem a origem, o **Identificador no Google** e os
    metadados, com botão de copiar.

12. Para remover o arquivo de teste do Google sem apagar o original do
    seu computador, clique em **Apagar no Google** e confirme. Para
    apagar vários de uma vez, marque as caixas na tabela, clique em
    apagar e digite a quantidade pedida para confirmar.

## Deu certo quando

- A faixa no alto da página mostra **Chave: guardada**, **Acervo deste
  espaço: ligado** e a contagem de documentos atualizada.
- O botão **Conferir com o Google** conclui sem erros.
- Na aba **Perguntas**, você consegue perguntar sobre um documento que
  ficou como **Pronto** e clicar na fonte para voltar a ele em
  **Documentos**.

## Se não funcionou

- **Apareceu "Chave recusada":** confira se copiou a chave inteira no
  Google AI Studio. Uma chave recém-criada pode levar cerca de um minuto
  para começar a valer. Clique em **Trocar chave** e teste de novo.
- **O arquivo foi recusado no envio:** o Acervo não aceita áudio nem
  vídeo (para um áudio, envie a transcrição em texto) e bloqueia
  arquivos que parecem conter senhas ou chaves. Se o formato não for
  aceito, converta para PDF ou texto.
- **Desliguei o Acervo, mas os arquivos sumiram do Google?** Não.
  Desligar o Acervo ou remover a chave apenas para novos envios e
  perguntas. Para tirar tudo do Google, apague os documentos ou use
  **Apagar repositório** antes de remover a chave.

## Próximo passo

- [Perguntar aos seus arquivos](perguntar-aos-seus-arquivos.md) para
  usar o Acervo no dia a dia.
- [Guia completo do Acervo](../acervo.md) para limites de tamanho,
  histórico de perguntas e uso pelo terminal.
