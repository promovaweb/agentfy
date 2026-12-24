# Como contribuir

O código do Agentfy é fechado. Este repositório recebe os relatos de problema,
os pedidos e as contribuições para as habilidades dos agentes.

## Relatar um problema ou fazer um pedido

Abra uma [issue](https://github.com/promovaweb/agentfy-core/issues/new/choose) e
escolha o formulário:

- **Problema**, quando algo não funcionou. Informe a versão, o sistema, o que
  você fez e o que apareceu. O resultado de `agentfy doctor` ajuda.
- **Pedido**, para uma melhoria. Conte a situação em que você precisou dela.

Antes de enviar, confira se o texto e as imagens não mostram senhas, chaves de
acesso ou dados de clientes. Dúvidas de uso vão para o
[Discord da Promovaweb](https://promovaweb.com/discord).

## Melhorar uma habilidade

As habilidades ficam em [`skills/`](skills/), uma pasta por habilidade, com o
texto em `SKILL.md`. Para propor uma mudança por *pull request*:

1. Faça um *fork* deste repositório e crie um *branch*.
2. Edite o `SKILL.md` da habilidade. Mantenha o cabeçalho com `name` e
   `description` e escreva em português.
3. Cite só comandos que existem. Confira cada um com `agentfy <comando> --help`.
4. Teste: instale a sua versão num espaço de teste, com
   `agentfy skills install <seu-usuário>/agentfy-core --space <id>`, e peça ao
   agente uma tarefa que use a habilidade.
5. Abra o *pull request* dizendo o que o agente fazia antes, o que passa a fazer
   e como você testou.

Uma habilidade é instrução para um agente que trabalha com os arquivos de quem a
instala. Por isso toda mudança é lida pela equipe da Promovaweb antes de entrar,
e não são aceitos textos que mandem o agente enviar dados para fora, apagar
arquivos fora da tarefa ou ignorar as regras de segurança.

Ao enviar uma contribuição para `skills/`, você concorda em publicá-la sob a
[licença MIT](skills/LICENSE) dessa pasta.
