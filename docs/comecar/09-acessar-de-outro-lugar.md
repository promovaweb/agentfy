# Acessar o Agentfy pelo celular ou de outro computador

Por padrão, o Agentfy só abre no computador onde foi instalado, no endereço
`http://127.0.0.1:4460`. Esta página mostra o jeito mais seguro de abrir o
aplicativo pelo celular, pelo notebook de casa ou pela equipe, sem expor o
servidor direto na internet.

## Antes de começar

- O Agentfy precisa estar instalado e funcionando na máquina principal (seu
  computador ou um servidor, como uma máquina na StayCloud). Veja
  [Instalar o Agentfy no seu computador](03-instalar.md).
- Você precisa ter acesso ao terminal dessa máquina para rodar dois
  comandos.

## Por que não abrir direto na internet

O Agentfy não tem HTTPS próprio. Abrir a porta 4460 direto na internet
deixa senhas e arquivos passando sem proteção. O caminho recomendado é usar
o **Tailscale**, que cria uma rede privada com HTTPS só entre os seus
aparelhos.

## Passos (com Tailscale)

1. **Instale o Tailscale nos aparelhos.** Instale na máquina onde o Agentfy
   roda e também no celular ou computador de onde você quer acessar. Entre
   com a mesma conta em todos.
2. **Ative o endereço seguro no painel do Tailscale.** No painel do
   Tailscale, abra **DNS** e ligue **MagicDNS** e **HTTPS Certificates**.
3. **Ligue o encaminhamento na máquina do Agentfy.** No terminal do
   computador ou servidor onde o Agentfy roda, execute:

   ```bash
   tailscale serve --bg 4460
   ```

   O terminal vai mostrar um endereço parecido com
   `https://servidor.sua-rede.ts.net`.

4. **Avise o Agentfy qual é o novo endereço.** Troque o endereço abaixo
   pelo que apareceu no passo anterior:

   ```bash
   agentfy service install --public-url https://servidor.sua-rede.ts.net
   ```

   Isso faz os links de convite, avisos e login funcionarem com o endereço
   certo. Se você não usa o serviço e roda à mão, use a mesma opção em
   `agentfy serve --public-url https://servidor.sua-rede.ts.net`.

5. **Abra no celular ou em outro computador.** Digite o endereço `https://`
   no navegador do aparelho ligado ao Tailscale e entre com seu usuário e
   senha.

<!-- imagem: tela do Agentfy aberta no navegador de um celular mostrando a barra superior e o menu recolhido -->

Para configurações mais avançadas, como um endereço fixo que não muda de
máquina, ou para ligar ao ChatGPT e ao Claude na web, siga o
[guia completo do Tailscale](../tailscale.md).

## Usar apenas na rede do escritório (sem internet)

Se todos os computadores estão no mesmo Wi-Fi ou na mesma rede local e você
não precisa de HTTPS, pode abrir o Agentfy na rede local usando o IP da
máquina:

```bash
agentfy service install --host 0.0.0.0 --public-url http://<IP-da-maquina>:4460
```

Evite esse modo em redes públicas ou compartilhadas.

## Deu certo quando

Você consegue abrir o endereço no celular ou em outro computador, fazer
login sem erro e gerar um link de convite que já sai com esse endereço novo.

## Se não funcionou

- **A página abre, mas o login é recusado:** o endereço digitado no
  navegador precisa ser idêntico ao informado em `--public-url`, inclusive
  com `https://` e a porta, se houver.
- **O navegador não encontra o endereço do Tailscale:** confira se o
  Tailscale está ligado no celular ou no outro computador e se o **MagicDNS**
  está ativo no painel.
- **No Windows com WSL, outros aparelhos da rede não alcançam o IP:** o WSL
  isola a rede por padrão. Instalar o Tailscale dentro do WSL é o caminho
  mais simples.

## Próximo passo

- Aprenda a manter tudo atualizado e protegido em
  [Atualizar e fazer cópia de segurança](10-atualizar-e-copia-de-seguranca.md).
- Se quiser ver todas as opções do Tailscale, leia
  [Abrir o Agentfy pelo Tailscale](../tailscale.md).
