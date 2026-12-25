# Atualizar o Agentfy e fazer cópia de segurança

Seus espaços, conversas, usuários e configurações ficam guardados no seu
computador. Esta página mostra como instalar versões novas com um clique e
como guardar uma cópia segura de tudo para não perder o trabalho se o disco
falhar.

## Antes de começar

- Para atualizar pela tela, você precisa entrar como **Dono** ou
  **Administrador**.
- Para fazer a cópia de segurança dos arquivos, você precisa de acesso ao
  computador ou servidor onde o Agentfy roda.

## Atualizar o Agentfy pela tela

Quando sai uma versão nova, a barra lateral avisa donos e administradores
com o botão **Atualizar agora**. As automações que estiverem rodando
continuam trabalhando durante a troca.

1. **Clique em "Atualizar agora"** no aviso da barra lateral. Se quiser ver
   antes o que mudou, abra **Configurações › Atualizações**, clique em
   **Conferir agora** e leia **Ver tudo o que mudou**.

   <!-- imagem: tela Configurações › Atualizações mostrando a versão atual, a versão disponível e o botão Atualizar agora -->

2. **Aguarde menos de um minuto.** O sistema baixa a versão nova, confere a
   assinatura da Promovaweb, faz uma cópia do banco de dados, troca o
   programa e reinicia sozinho. A página recarrega automaticamente.
3. **Se precisar desfazer:** na mesma tela **Configurações › Atualizações**,
   a seção **Histórico** traz o botão **Voltar à versão anterior**. Se a
   versão nova não conseguir abrir, o próprio Agentfy volta sozinho para a
   anterior.

> **Atenção ao voltar de versão:** se a versão antiga não conseguir ler o
> formato novo dos dados, a tela avisa antes que o que foi feito depois da
> atualização se perde. Você confirma antes de prosseguir.

## Fazer uma cópia de segurança

O Agentfy **não faz cópia de segurança completa sozinho**. A cópia que ele
cria antes de atualizar guarda apenas o banco de dados e fica no mesmo disco.

Para se proteger de verdade, guarde uma cópia em outro disco ou em um
serviço de armazenamento seguro:

1. **Confira quanto os dados ocupam (opcional).** Em **Configurações ›
   Dados deste computador**, veja o tamanho do banco, dos anexos e o espaço
   livre no disco. Clique em **Conferir agora** se quiser validar tudo
   antes.
2. **Encerre o Agentfy.** No terminal da máquina onde ele roda, pare o
   serviço:

   ```bash
   agentfy service stop
   ```

   Se você não usa o serviço, volte ao terminal do `agentfy serve` e aperte
   `Ctrl+C`. Feche também os programas de IA ligados ao Agentfy.

3. **Copie a pasta de dados inteira.**

   ```bash
   cp -a ~/.agentfy ~/agentfy-copia-$(date +%F)
   ```

   Leve a pasta inteira, sem pular arquivos. Sem o arquivo `keys/vault.key`,
   as credenciais guardadas (como a chave do Acervo) não abrem mais.

4. **Copie também as pastas dos seus espaços.** Elas ficam nos caminhos que
   você escolheu ao criar cada espaço, fora da pasta `~/.agentfy/`.
5. **Ligue o Agentfy novamente.**

   ```bash
   agentfy service start
   ```

   (Ou `agentfy serve`, se você roda à mão.)

6. **Mova a cópia para outro lugar.** Copie a pasta gerada para um HD
   externo ou armazenamento protegido. Lembre que essa cópia contém usuários
   e credenciais.

Para aprender a restaurar uma cópia ou ver o que há em cada subpasta, leia
[Onde ficam os arquivos](../arquivos.md#fazer-uma-cópia-de-segurança).

## Deu certo quando

- Na atualização: **Configurações › Atualizações** mostra o número novo da
  versão e a mensagem "Você está com a versão mais nova."
- Na cópia de segurança: a pasta copiada contém `data/`, `keys/vault.key` e
  os arquivos dos seus espaços estão guardados fora do disco principal.

## Se não funcionou

- **O botão "Atualizar agora" diz que há automações agendadas para agora:**
  o Agentfy fica fora do ar por alguns segundos ao reiniciar. Cancele, espere
  a automação começar ou terminar e atualize depois.
- **A atualização automática falhou por permissão ou falta de internet:**
  o sistema mantém a versão antiga funcionando. Você pode conferir o motivo
  na tela ou atualizar à mão seguindo
  [Atualizar à mão](../install.md#à-mão).
- **O disco está com menos de 1 GB livre:** a atualização e novos anexos
  podem falhar. Libere espaço na máquina antes de atualizar.

## Para quem é técnico

Pelo terminal você pode conferir, aplicar ou desfazer atualizações com:

```bash
agentfy update check
agentfy update apply
agentfy update rollback
```

## Próximo passo

- Parabéns por completar o caminho inicial. Agora explore os
  [Conceitos](../conceitos/README.md) ou escolha um guia prático em
  [Tutoriais](../tutoriais/README.md).
