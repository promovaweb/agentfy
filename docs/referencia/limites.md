# Confira os tamanhos, os formatos e as quantidades

Um arquivo não subiu, um texto foi recusado ou você quer saber se o seu material cabe. Os
números desta página são os da versão 0.16.0.

Cada programa de IA tem limites próprios, que dependem do seu plano. Eles não estão aqui.
Consulte o site do fornecedor.

## Arquivos

| Onde | Limite |
| --- | --- |
| Anexo de uma mensagem do Chat | 25 MB por arquivo e 10 arquivos por mensagem |
| Anexo de uma automação | 50 MB por arquivo |
| Envio pela tela Arquivos | 50 MB por arquivo |
| Mídias | 50 MB por arquivo (5 MB para SVG) |
| Soma dos anexos de automações | 2 GB por espaço e 10 GB no total |
| Soma das mídias | 2 GB por espaço e 10 GB no total |
| Logo e ícone do sistema | PNG ou JPEG de até 1 MB |

A tabela traz os valores que já vêm no Agentfy. No arquivo de configuração, quem cuida do
computador pode mudar os limites dos anexos de automações, da tela Arquivos e de Mídias. O do
Chat é fixo.

### Formatos

- **Mídias:** PNG, JPEG, WebP, GIF, SVG, PDF, MP4, WebM, MP3 e WAV.
- **Biblioteca:** textos, PDF e imagens PNG, JPEG, WebP e GIF. Cada texto tem até 5 MB. Cada
  coleção tem até 2.000 arquivos.
- **Recusados em anexos:** programas e scripts, como `.exe`, `.msi`, `.bat`, `.sh`, `.jar` e
  `.dmg`, além de arquivos de senha e de chave.

## Textos

| O quê | Limite |
| --- | --- |
| Mensagem do Chat | 50.000 caracteres |
| Pedido de uma automação | 20.000 caracteres |
| Título de uma automação | 120 caracteres |
| Comentário numa automação | 8.000 caracteres e 5 anexos |
| Memória de um projeto ou assistente | 20.000 caracteres, com 20 versões guardadas |
| Descrição de um projeto | 2.000 caracteres |
| Nome de um espaço | 120 caracteres |
| Nome do sistema | 2 a 40 letras |

## Agentes, assistentes e automações

| O quê | Limite |
| --- | --- |
| Agentes trabalhando ao mesmo tempo | 4 de início, ajustável de 1 a 64 |
| Agentes na equipe | 200 |
| Texto de "como deve trabalhar" na ficha | 20.000 caracteres |
| Agentes numa automação ou numa etapa | 5 |
| Etapas numa automação | 20 |
| Etiquetas numa automação | 10, com até 30 letras cada |
| Agentes num assistente | 5 |
| Verificações num assistente | 50, com até 10.000 caracteres cada |
| De quanto em quanto tempo o assistente acorda | De 5 minutos a 7 dias |

- O limite de agentes ao mesmo tempo fica em **Configurações › Configurações**. Quando ele é
  atingido, os trabalhos novos esperam na fila.
- Um assistente que falha 3 vezes seguidas para sozinho e avisa.
- Uma automação mensal aceita os dias 1 a 28 ou o último dia do mês.
- Se o computador estava desligado na hora marcada, a automação ainda roda quando o atraso é
  de até 15 minutos.

## Conhecimento

| O quê | Limite |
| --- | --- |
| Título de um item | 160 caracteres |
| Resumo de um item | 400 caracteres |
| Etiquetas num item | 20, com até 40 letras cada |
| Itens marcados com **A IA sempre lê** | 5 por espaço |
| Texto que a IA recebe desses itens | 3.000 letras por item e 8.000 no total |
| Texto que a IA recebe dos itens que você escolhe | 12.000 letras por item e 40.000 no total |
| Itens sugeridos em **Pode ser útil** | 5 |
| Rascunho em **Para revisar** | Fica guardado por 7 dias |

Um item maior do que isso continua inteiro no espaço. A IA recebe o começo dele. Para textos
longos, divida por assunto.

## Artefatos

| O quê | Limite |
| --- | --- |
| Tamanho de cada versão | 16 MB |
| Artefatos numa automação | 20 |
| Versões de um artefato | 100 |
| Texto do pedido de um artefato | 2.000 caracteres |

## Acervo

| O quê | Limite |
| --- | --- |
| Tamanho de um arquivo | 100 MB |
| Arquivos no Acervo de um espaço | 1.000 |
| Perguntas por espaço | 100 em 24 horas de início. O valor 0 tira o limite |
| Histórico de perguntas | 90 dias |

O Acervo não recebe áudio, vídeo nem as imagens de Mídias. De uma gravação, envie a transcrição. O Google
também aplica limites conforme a sua conta. Veja
[Acervo](../acervo.md).

## Pessoas e acesso

| O quê | Limite |
| --- | --- |
| Senha | 10 caracteres ou mais |
| Convite | Um uso, por 7 dias |
| Link de senha nova | Um uso, por 24 horas |
| Tempo conectado | 30 dias. Depois é preciso entrar de novo |
| Senhas erradas seguidas | 5 por pessoa. Depois, espera de 1 minuto |
| Chaves de acesso | 50 por pessoa |

## Folha de ponto e Calendário

Cada consulta mostra até 366 dias.

## Próximo passo

- [Solução de problemas](../ajuda/solucao-de-problemas.md), se algo foi recusado e você não
  sabe o motivo.
- [Mídias](../midias.md) e [Conhecimento](../conhecimento.md), para organizar o que não coube.
