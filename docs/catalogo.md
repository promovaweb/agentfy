# Agentes prontos e tipos de artefato

O Agentfy tem dois catálogos na internet, mantidos no
[repositório público](https://github.com/promovaweb/agentfy):

- **Agentes:** fichas prontas para contratar em 20 áreas (Conteúdo, Marketing,
  Atendimento, Vendas, Sites e sistemas, Relatórios, Administração, Programação,
  Redes sociais, Vídeo e áudio, Imagens e design, Financeiro e contabilidade,
  Jurídico, Pessoas e RH, Produto, Sucesso do cliente, Gestão e negócios, Mentores,
  Formatadores e analisadores e Integrações), cada um com foto de rosto em pixel art
  (`avatar.svg`) segura e pronta para recorte circular.
- **Tipos de artefato:** formatos de página que os agentes sabem montar, como
  relatório, tabela e apresentação.

O catálogo é lido quando você abre a tela, e o que já foi lido fica guardado no
computador. Todos podem consultar. Só o dono e os administradores contratam, instalam,
atualizam e removem.

## Contratar um agente do catálogo

1. Abra **Agentes**, no grupo Equipe do menu, e clique em **Contratar agente**.
2. Escolha **Catálogo de agentes**. A tela mostra os primeiros agentes de cada área, e
   **Ver os 28 de Conteúdo**, por exemplo, abre a área inteira. Você também pode buscar
   por nome, área ou pelo que precisa, com ou sem acento.
3. Ligue **Só os que eu ainda não tenho** para esconder quem já está na equipe.
4. Clique no agente para ler a ficha inteira: o que ele faz, o que pode fazer, os
   limites e os exemplos.
5. Clique em **Contratar**, na própria linha, ou em **Contratar agente**, na ficha. Ele
   entra na equipe e abre o Primeiro dia. Com **Contratar e abrir ficha**, você já ajusta
   nome, cargo e gestor.

A foto que você vê no catálogo é a que o agente tem na equipe. Se o catálogo não tiver a
foto, ou se ela não chegar, o Agentfy desenha um rosto próprio para ele. A contratação
funciona do mesmo jeito.

Membros encontram o mesmo catálogo em **Agentes › Ver catálogo**, só para consulta.

Pelo terminal:

```bash
agentfy catalog agents list --area content
agentfy catalog agents show content/writer
agentfy catalog agents install content/writer
```

## Atualizar um agente

O agente que veio do catálogo mostra **Origem** na página dele. Quando sai uma versão
nova da ficha, aparece um aviso. Nada muda sozinho:

1. Clique em **Ver o que mudou** para comparar a ficha de hoje com a nova.
2. Clique em **Atualizar** e confirme.

A atualização troca os campos da ficha pelos da versão nova, inclusive o nome. O que
você tinha ajustado neles é substituído. Gestor, espaços e anotações ficam como estão.

Pelo terminal, `--dry-run` mostra a diferença sem mudar nada. O código do agente aparece
em `agentfy agents list`:

```bash
agentfy catalog agents update content/writer --agent <id> --dry-run
agentfy catalog agents update content/writer --agent <id>
```

## Instalar um tipo de artefato

1. Abra **Artefatos** e clique em **Tipos de artefato**.
2. Em **Disponíveis**, clique num tipo para ver a prévia em tamanho grande.
3. Clique em **Instalar**. Ele passa a aparecer em **Criar artefato** e no pedido de
   uma automação nova.

Quinze tipos já vêm com o Agentfy e não podem ser removidos.

```bash
agentfy catalog artifacts list
agentfy catalog artifacts install <tipo>
```

## Atualizar ou remover um tipo

Na página do tipo, **Atualizar** aparece quando há versão nova, e **Remover** nos que
você instalou. Os artefatos já feitos continuam abrindo depois da remoção.

```bash
agentfy catalog artifacts update <tipo>
agentfy catalog artifacts remove <tipo>
```

## Sem internet

A tela mostra a cópia guardada no computador e avisa. Se o catálogo nunca foi lido,
aparecem os agentes e os tipos que vieram com o Agentfy. O que ainda não foi baixado só
abre quando a internet voltar. As fotos nunca impedem a tela de abrir: a que ainda não
foi baixada dá lugar a um rosto desenhado pelo Agentfy. Clique em **Tentar de novo** para ler outra vez.

## Enviar o seu

Você pode mandar um agente ou um tipo de artefato para o catálogo. O
[guia de contribuição](https://github.com/promovaweb/agentfy/blob/main/CONTRIBUTING.md)
explica cada passo.
