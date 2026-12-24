# Abrir o Agentfy pelo Tailscale

O Agentfy não tem HTTPS próprio e não deve ficar aberto direto na internet. O
[Tailscale](https://tailscale.com/) resolve as duas coisas: cria uma rede privada
entre os seus aparelhos e entrega um endereço com HTTPS que só quem está nessa rede
consegue abrir.

Há dois jeitos. Comece pelo primeiro, que serve para a maioria dos casos.

| Jeito | Endereço que você abre | Quando usar |
| --- | --- | --- |
| [Proxy do Tailscale](#proxy-do-tailscale) | `https://<máquina>.<sua-rede>.ts.net` | um Agentfy numa máquina sua |
| [Serviço do Tailscale](#serviço-do-tailscale) | `https://agentfy.<sua-rede>.ts.net` | endereço fixo, que não muda se o Agentfy trocar de máquina |

## Antes de começar

1. Instale o Tailscale na máquina do Agentfy e nos aparelhos que vão abri-lo, e
   entre com a mesma conta. O passo a passo está na
   [documentação do Tailscale](https://tailscale.com/docs/install).
2. No painel do Tailscale, em **DNS**, ligue o **MagicDNS** e os **HTTPS
   Certificates**. Sem isso, o endereço com HTTPS não é criado. Ao ligar os
   certificados, o nome da máquina e o da sua rede passam a constar num registro
   público de certificados.
3. Deixe o Agentfy escutando só na própria máquina, que é o padrão. Não use
   `--host 0.0.0.0`: quem atende os outros aparelhos é o Tailscale.

## Proxy do Tailscale

O comando `tailscale serve` recebe os acessos com HTTPS e os repassa ao Agentfy.

1. Na máquina do Agentfy, ligue o proxy para a porta do Agentfy:

   ```bash
   tailscale serve --bg 4460
   ```

   O comando responde com o endereço, parecido com
   `https://servidor.rede-exemplo.ts.net`. Se pedir para abrir um link, abra: é o
   Tailscale liberando o recurso na sua rede.

2. Conte ao Agentfy qual é o endereço dele. Assim os convites, os avisos e os links
   saem certos:

   ```bash
   agentfy service install --public-url https://servidor.rede-exemplo.ts.net
   ```

   Sem o serviço, use a mesma opção em `agentfy serve`.

3. Abra o endereço em qualquer aparelho da sua rede do Tailscale.

Se a porta 443 da máquina já estiver em uso por outro site, escolha outra para o
Agentfy e inclua o número no endereço:

```bash
tailscale serve --bg --https=8443 4460
agentfy service install --public-url https://servidor.rede-exemplo.ts.net:8443
```

Para ver o que está ligado e para desligar:

```bash
tailscale serve status
tailscale serve --https=443 off
```

## Serviço do Tailscale

Um serviço do Tailscale tem nome e endereço próprios, separados da máquina. O
Agentfy pode mudar de computador sem o endereço mudar. Pede a versão 1.86 ou mais
nova do Tailscale e alguém com papel de administrador na rede.

1. **Crie o serviço.** No painel do Tailscale, abra **Services**, escolha
   **Advertise** e **Define a Service**. Dê o nome `agentfy` e o ponto de entrada
   `tcp:443`.
2. **Prepare a máquina.** Só uma máquina identificada por *tag* pode atender um
   serviço. Uma máquina ligada com a conta de uma pessoa não serve. A
   [página de tags](https://tailscale.com/kb/1068/tags) mostra como criar a tag e
   aplicá-la.
3. **Ligue o Agentfy ao serviço**, na máquina dele:

   ```bash
   tailscale serve --service=svc:agentfy --https=443 4460
   ```

4. **Aprove a máquina.** No painel, em **Services**, abra o serviço `agentfy` e
   aprove a máquina que apareceu em **Service hosts**.
5. **Libere o acesso.** Nas regras de acesso da rede, permita que as pessoas e os
   aparelhos certos cheguem a `svc:agentfy`.
6. **Conte ao Agentfy o endereço:**

   ```bash
   agentfy service install --public-url https://agentfy.rede-exemplo.ts.net
   ```

Para tirar a máquina do serviço:

```bash
tailscale serve clear svc:agentfy
```

Os nomes das telas do painel podem mudar. Na dúvida, siga a
[documentação dos serviços do Tailscale](https://tailscale.com/docs/features/tailscale-services).

## Usar com o Claude e o ChatGPT

Programas de IA instalados em aparelhos da sua rede do Tailscale alcançam o Agentfy
pelo endereço acima, terminado em `/mcp`.

O Claude e o ChatGPT na web ficam fora da sua rede e não alcançam um endereço
privado. Para eles, o Agentfy precisa de um endereço público com HTTPS. O Tailscale
tem o `tailscale funnel` para isso, mas ele abre o Agentfy para a internet inteira:
só use com senhas fortes em todas as contas e sabendo quem tem convite.

## Se não abrir

- **O navegador não acha o endereço:** o aparelho está fora do Tailscale ou o
  MagicDNS está desligado.
- **Aviso de certificado:** os HTTPS Certificates estão desligados no painel, ou o
  certificado ainda está sendo emitido. Espere um minuto e tente de novo.
- **A página abre, mas o login é recusado:** o endereço que você abriu é diferente
  do informado em `--public-url`. Os dois precisam ser iguais, com a porta.
- **`tailscale serve` reclama de permissão:** rode com `sudo`, ou libere o seu
  usuário uma vez com `sudo tailscale set --operator=$USER`.
- **O serviço fica pendente:** falta a aprovação da máquina no painel.
