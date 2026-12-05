# Política de Privacidade — SniperLink

**Última atualização: 5 de dezembro de 2026**

O SniperLink é uma extensão de navegador para o jogo PokeIdle (pokeidle.io). Este documento
explica, de forma direta, o que a extensão faz com dados.

## Resumo

**O SniperLink não coleta, não transmite e não vende nenhum dado pessoal.** Não há servidor,
não há conta, não há cadastro, não há analytics e não há publicidade.

## Que dados a extensão guarda

A extensão guarda, **apenas no seu próprio computador**, usando o armazenamento local do
navegador (`chrome.storage.local` e `chrome.storage.session`):

- as regras de compra que você cria (item ou pokémon procurado e teto de preço);
- as configurações dos alertas e da aparência do painel;
- o histórico das suas compras e disparos dentro do jogo;
- preferências de exibição do painel.

Esses dados ficam no seu navegador, no seu computador. Eles **não são enviados para o
desenvolvedor nem para terceiros**, e não saem do seu aparelho. Se você desinstalar a
extensão, o navegador apaga esses dados.

## Onde a extensão funciona

A extensão só é executada em `https://pokeidle.io/*`. Ela não lê, não altera e não acessa
nenhum outro site.

Dentro dessa página, ela lê as informações do Mercado da Comunidade do próprio jogo para
montar o painel — a mesma informação que já está visível para você na tela do jogo.

## Conexões com outros endereços

Para mostrar as artes dos pokémon no painel, a extensão carrega **imagens** do repositório
público de sprites do PokeAPI, hospedado no GitHub
(`raw.githubusercontent.com/PokeAPI/sprites`).

São apenas imagens: nenhum código é baixado e executado, e nenhum dado seu é enviado nesse
pedido. Como em qualquer carregamento de imagem na internet, o servidor que hospeda esses
arquivos pode registrar o endereço de IP de quem pediu a imagem, da mesma forma que
aconteceria ao abrir qualquer página comum.

## Permissões e por que são necessárias

- **`storage`** — para guardar, no seu computador, as regras, os alertas, o histórico e as
  preferências descritas acima.
- **`https://pokeidle.io/*`** — para a extensão funcionar dentro do site do jogo: ler a lista
  do mercado e exibir o painel sobre a página.

Nenhuma outra permissão é solicitada.

## Dados de categorias sensíveis

A extensão **não** coleta informações de identificação pessoal, de saúde, financeiras ou de
pagamento, de autenticação, comunicações pessoais, localização, histórico de navegação,
atividade do usuário fora do jogo nem conteúdo de outros sites.

## Crianças

A extensão não é direcionada a crianças e não coleta dados de ninguém.

## Mudanças nesta política

Se esta política mudar, a data no topo deste documento será atualizada.

## Contato

Dúvidas sobre privacidade: **contatobonnyt@gmail.com**

---

# Privacy Policy — SniperLink (English)

**Last updated: December 5, 2026**

SniperLink is a browser extension for the game PokeIdle (pokeidle.io).

**SniperLink does not collect, transmit, or sell any personal data.** There is no server, no
account, no analytics, and no advertising.

**What is stored:** your buy rules, alert and appearance settings, purchase history, and panel
preferences are saved **only on your own computer**, using the browser's local storage
(`chrome.storage.local` and `chrome.storage.session`). This data is never sent to the developer
or to any third party. Uninstalling the extension removes it.

**Where it runs:** only on `https://pokeidle.io/*`. It does not read or modify any other site.
Within that page it reads the game's own Community Market data to build the panel.

**External requests:** the extension loads pokémon artwork **images** from the public PokeAPI
sprites repository on GitHub (`raw.githubusercontent.com/PokeAPI/sprites`). These are images
only — no remote code is downloaded or executed, and no user data is sent. As with any image
request on the web, the hosting server may log the requesting IP address.

**Permissions:** `storage` (to save your rules, alerts, history, and preferences locally) and
`https://pokeidle.io/*` (so the extension can run inside the game's site). No other permissions
are requested.

**Sensitive categories:** the extension does not collect personally identifiable information,
health, financial or payment information, authentication information, personal communications,
location, web history, user activity outside the game, or website content.

**Contact:** contatobonnyt@gmail.com
