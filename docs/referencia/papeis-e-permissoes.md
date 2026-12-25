# Escolha o papel certo para cada pessoa

Você vai convidar alguém e precisa escolher entre Dono, Administrador e Membro. Esta página
mostra o que cada papel libera, para você dar acesso ao necessário.

No fim, você sabe qual escolher e o que muda quando troca o papel de alguém.

## Em uma frase

- **Dono:** faz tudo, inclusive cuidar da instalação e dos outros donos.
- **Administrador:** cuida de pessoas, espaços e agentes. Não mexe na instalação nem nos
  donos.
- **Membro:** usa os espaços que o incluíram.

Na dúvida, comece por Membro. Você pode mudar depois.

## O que cada papel pode fazer

### Pessoas e instalação

| Ação | Dono | Administrador | Membro |
| --- | --- | --- | --- |
| Instalar, atualizar e ligar o Herdr | Sim | Não | Não |
| Convidar, mudar ou desativar um Dono | Sim | Não | Não |
| Convidar e cuidar de Administradores e Membros | Sim | Sim | Não |
| Atualizar o Agentfy | Sim | Sim | Não |
| Ver os dados deste computador | Sim | Sim | Não |
| Mudar nome, logo e cores do sistema | Sim | Sim | Não |
| Trocar a própria senha, o modo e as próprias cores | Sim | Sim | Sim |

### Espaços e agentes

| Ação | Dono | Administrador | Membro |
| --- | --- | --- | --- |
| Criar, editar e arquivar espaços | Sim | Sim | Não |
| Escolher quem usa cada espaço | Sim | Sim | Não |
| Ver um espaço | Todos | Todos | Só os dele |
| Contratar, ajustar e afastar agentes | Sim | Sim | Não |
| Conversar com os agentes e dar trabalho a eles | Sim | Sim | Nos espaços dele |
| Mudar programas de IA, habilidades e conexões | Sim | Sim | Não |
| Guardar credenciais | Sim | Sim | Não |

### Trabalho do dia

| Ação | Dono | Administrador | Membro |
| --- | --- | --- | --- |
| Criar conversas, projetos, assistentes e automações | Sim | Sim | Nos espaços dele |
| Marcar um assistente como **Pode agir sozinho** | Sim | Sim | Não |
| Ler, enviar, editar e apagar arquivos | Sim | Sim | Nos espaços dele |
| Salvar uma versão da pasta do espaço | Sim | Sim | Não |
| Corrigir a folha de ponto | Sim | Sim | Não |

Se um Membro mudar o texto de uma verificação que podia agir sozinha, ela volta para **Só
avisar**. Alguém da gestão precisa liberar de novo.

### Conhecimento, Mídias e Acervo

| Ação | Dono | Administrador | Membro |
| --- | --- | --- | --- |
| Ler e guardar conhecimento do espaço | Sim | Sim | Nos espaços dele |
| Criar e mudar coleções na Biblioteca | Sim | Sim | Não |
| Enviar e mudar mídias do espaço | Sim | Sim | Nos espaços dele |
| Cuidar das mídias de **Todos os espaços** | Sim | Sim | Não |
| Ligar o Acervo e cuidar da chave | Sim | Sim | Não |
| Enviar um item do espaço ao Acervo já ligado | Sim | Sim | Nos espaços dele |
| Usar **Perguntar** | Sim | Sim | Nos espaços dele |

O item **Acervo** do menu é da gestão. O Membro pergunta pela aba **Perguntar**, em
Conhecimento.

## Regras que valem sempre

- Existe pelo menos um Dono ativo. O último não pode ser desativado nem rebaixado.
- A mudança de papel vale na hora, sem a pessoa sair e entrar.
- Desativar uma pessoa encerra o acesso dela e cancela as chaves que ela criou. O que ela
  fez continua no lugar.
- Dentro de um espaço, não há papel menor. Quem está incluído vê todas as conversas e todos
  os arquivos dele. Separe em outro espaço o que é reservado.

## Convites e senha

- O link de convite funciona uma vez e vale por 7 dias.
- O link para criar uma senha nova funciona uma vez e vale por 24 horas.
- A senha precisa ter pelo menos 10 caracteres.
- Só um Dono convida outro Dono.

Veja como fazer em [Convidar a equipe](../comecar/08-convidar-a-equipe.md).

## O papel não limita o agente

O papel vale para pessoas. O programa de IA roda com o usuário do computador e pode alcançar
outras pastas dele. O que a ficha do agente proíbe é uma instrução que ele segue, não uma
trava. Leia [Privacidade e segurança](privacidade-e-seguranca.md) antes de incluir muita
gente.

## Para quem é técnico

- O terminal age em nome do primeiro Dono ativo. Quem acessa o terminal com o usuário do
  Agentfy tem, na prática, o poder do Dono. `--as <usuário>` age com o papel de outra pessoa.
- As chaves de acesso agem em nome da pessoa que as criou, dentro das permissões marcadas na
  criação.

## Próximo passo

- [Telas](telas.md), para saber o que cada papel vê.
- [Entenda os espaços](../conceitos/espacos.md).
