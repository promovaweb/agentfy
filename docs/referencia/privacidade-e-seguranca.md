# Saiba onde ficam os seus dados e o que sai do computador

Você vai colocar contratos, números e dados de clientes no Agentfy. Antes disso, quer saber
quem pode ver e para onde vão.

Esta página responde sem rodeio, inclusive sobre o que o Agentfy não protege.

## O resumo

- Os dados do Agentfy ficam no computador onde ele roda.
- O que você pede à IA, junto com o que ela lê para responder, segue para a empresa do
  programa de IA que você usa.
- O Acervo e as conexões mandam dados para outras empresas só depois que alguém da gestão
  liga.
- Quem acessa o computador do Agentfy com o mesmo usuário consegue ler tudo.

## Onde os dados ficam

| O quê | Onde |
| --- | --- |
| Pessoas, conversas, automações, chaves cifradas | Na pasta de dados, em geral `~/.agentfy` |
| Arquivos, projetos e conhecimento de um espaço | Na pasta que você escolheu para o espaço |
| Documentos do Acervo | No Google, na conta da chave que você cadastrou |

O endereço da pasta de dados aparece em **Configurações › Dados deste computador**. Se o
Agentfy está num servidor alugado, por exemplo na StayCloud, os dados ficam nesse servidor. O
mapa completo está em [Onde ficam os arquivos](../arquivos.md).

## O que sai do computador

| Quando | O que sai | Para onde |
| --- | --- | --- |
| Você faz um pedido à IA | O pedido, o conhecimento escolhido e os arquivos que ela ler | A empresa do programa de IA |
| O Acervo está ligado e você envia um arquivo | O arquivo inteiro | Google |
| Alguém da gestão ligou **Manter o Conhecimento deste espaço no Acervo** | Cada item novo ou mudado do Conhecimento, sozinho | Google |
| Você pergunta ao Acervo | A pergunta | Google |
| Um agente usa uma conexão | O que ele lê e envia naquela ferramenta | A ferramenta ligada (e o intermediário, como o Composio, quando houver) |
| Você abre o catálogo ou o Agentfy confere atualizações, o que ele faz sozinho | O pedido da página, sem os seus dados | GitHub |
| Alguém liga o Agentfy ao ChatGPT ou ao Claude | O que a pessoa pedir por lá | OpenAI ou Anthropic |

Cada empresa tem as próprias regras sobre guardar o conteúdo e usá-lo para treinar modelos.
Elas mudam conforme o plano. Leia as do seu programa de IA antes de enviar dado de cliente.

### Antes de ligar o Acervo

Numa conta do Google sem cobrança ativa, o Google pode usar o conteúdo para melhorar os
produtos dele e pessoas podem ler. Com a cobrança ativa, as regras do Google dizem que
não usa. Essas regras são do Google e podem mudar: confira as atuais antes de enviar dado de
cliente. A tela mostra esse aviso.
Alguém da gestão precisa aceitar antes do primeiro envio.

Desligar o Acervo não apaga o que já foi enviado. Apague os documentos na página **Acervo**.

## Como o Agentfy protege

- **Senhas das pessoas.** O sistema guarda um código calculado a partir da senha, não a
  senha.
- **Chaves de outros serviços.** Ficam cifradas e não aparecem de novo na tela.
- **Tentativas de senha.** Depois de 5 erros seguidos, a pessoa espera 1 minuto.
- **Espaços.** O Membro só abre os espaços que o incluíram.
- **Arquivos de senha.** Anexos e Acervo recusam arquivos de senha e de chave. Se a IA prepara
  um conhecimento e encontra uma senha, o trecho vira `[removido]`.
- **Atualizações.** O Agentfy confere se a versão nova é mesmo da Promovaweb e copia o banco
  de dados antes de mudar.

Essas conferências procuram os casos conhecidos e podem deixar passar algo. Não conte com
elas para guardar senhas em conversa ou arquivo.

## O que o Agentfy não protege

**O agente tem acesso amplo.** Os programas de IA abrem com permissão para agir sem perguntar a
cada passo. Eles usam o mesmo usuário do Agentfy. Um agente pode ler e mudar arquivos fora da
pasta do espaço.

**As regras da ficha são instruções.** "Só avisar", "não pode apagar" e as pastas proibidas dizem
ao agente como agir. Elas não travam o computador.

**Quem tem a pasta de dados tem as chaves.** O arquivo que abre as credenciais fica nela. Cuide
da cópia de segurança como cuida de uma senha.

**Não há cópia automática completa.** Você precisa fazer a sua. Veja
[Atualizar e copiar os dados](../comecar/10-atualizar-e-copia-de-seguranca.md).

## Cuidados que valem a pena

1. **Use** um computador ou servidor só para o Agentfy quando o trabalho for sensível.
2. **Separe** em espaços diferentes o que pessoas diferentes podem ver.
3. **Ligue** só as conexões que vai usar, com o menor acesso que a ferramenta oferecer.
4. **Prefira** conexões que só leem quando a verificação for automática.
5. **Tire** nomes, documentos e telefones do material que não precisa deles.
6. **Copie** a pasta de dados e as pastas dos espaços com regularidade.
7. **Desative** a conta de quem saiu da equipe no mesmo dia.

## Abrir o Agentfy de outro lugar

Ao ser instalado, o Agentfy responde só no próprio computador. Para usar em outros aparelhos, o
caminho recomendado é o Tailscale, uma rede particular entre os seus aparelhos. Veja
[Tailscale](../tailscale.md). Não abra o endereço direto para a internet sem HTTPS.

## Encontrou uma falha de segurança?

Não conte os detalhes numa página pública. Use a página de contato da Promovaweb:
<https://promovaweb.com/contato/>.

## Para quem é técnico

- As senhas usam PBKDF2-SHA256 com sal e 310.000 iterações.
- As credenciais usam AES-256-GCM. A chave está em `keys/vault.key`, dentro da pasta de dados.
  Ela protege uma cópia do banco sozinha, não um computador invadido.
- A pasta de dados é criada com permissão `0700` e o banco, em SQLite, com `0600`.
- `AGENTFY_HOME` muda o lugar da pasta de dados.
- O endereço padrão é `127.0.0.1:4460`. O Agentfy não tem HTTPS próprio. Use Tailscale ou um
  servidor de entrada com HTTPS.
- Se um ativo de atualização não confere com a assinatura, a troca não é feita.
- Os programas de IA abrem com as opções de permissão liberada de cada um, como
  `--dangerously-skip-permissions` no Claude Code.

## Próximo passo

- [Onde ficam os seus dados](../conceitos/onde-ficam-seus-dados.md), em linguagem mais simples.
- [Papéis e permissões](papeis-e-permissoes.md).
