# Vendaê

SaaS multi-tenant de e-commerce: cada empresa cria sua própria loja,
catálogo de produtos e checkout, com um painel de plataforma pra
administrar os tenants e a assinatura de cada um.

> Este é o showcase do projeto legado Vendaê. A evolução atual do produto está em [andree911/azelli](https://github.com/andree911/azelli).`r`n`r`n> O código deste produto é privado (é um SaaS real, com lojas e clientes de
> verdade). Este repositório é só a vitrine — a história, as decisões e o
> link do demo.

## O que é

Cada empresa (tenant) tem sua loja isolada em `/loja/:slug`, com catálogo,
carrinho e checkout próprios, e um painel administrativo pra gerenciar
produtos, pedidos e estoque. Um super-admin de plataforma gerencia todos os
tenants e a moderação. Produtos podem ser vendidos por unidade, por peso ou
sob encomenda — cobrindo desde loja de roupa até padaria e confeitaria.
Baixa de estoque é automática a cada pedido pago, com dashboard de vendas.

## Demo

🔗 [vendae-ueou.vercel.app](https://vendae-ueou.vercel.app/) — login
pré-configurado, sem qualquer chave de pagamento real conectada:

- **E-mail:** `demo@vendae.app`
- **Senha:** `S4ZLEPPv`

## Stack

- **Backend:** Node.js + TypeScript, Express, MongoDB/Mongoose, JWT
- **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS
- **Pagamento:** Stripe (assinatura da plataforma) + Mercado Pago (checkout
  do cliente final, Pix)
- **Deploy:** Docker + Traefik numa VPS compartilhada, TLS automático
- **Testes:** Vitest + Supertest, MongoDB em memória, CI no GitHub Actions

## Decisões de produto

**1. O pivô pra multi-tenant.** O projeto começou como uma loja única
(catálogo, carrinho, checkout). Virou SaaS quando o modelo de dados foi
reestruturado em torno de um `Tenant`: `User`, `Product`, `Cart` e `Order`
passaram a ser escopados por `tenantId`, com rotas separadas por
responsabilidade (`/platform` pro super-admin, `/store/:slug` pra loja
pública, `/admin` pra gestão autenticada da empresa) e roles dedicados
(`platform_admin`/`owner`/`admin`/`customer`).

**2. Dois provedores de pagamento, por um motivo específico.** Pix via
Stripe é invite-only pra contas brasileiras — não dava pra resolver só
configurando `payment_method_types`. A saída foi usar Mercado Pago (Pix
nativo, sem convite) pro checkout do cliente final, mantendo Stripe só pra
cobrança recorrente da assinatura da plataforma (cartão). O contrato do
`paymentLink` no pedido ficou agnóstico ao provedor por trás.

**3. Assinatura da plataforma com duas formas de pagamento.** Cartão via
Stripe Billing (recorrência automática, portal de autoatendimento) ou Pix
avulso via Mercado Pago (cobrança manual a cada ~30 dias, porque o "Pix
Automático" do Banco Central ainda estava em rollout). Lojas sem
assinatura ativa recebem 402 nas ações que dependem da loja estar
operando (criar produto, convidar equipe) — gerenciar o que já existe
continua liberado.

**4. Webhook validado, testável sem credencial real.** O endpoint de
webhook do Mercado Pago valida a assinatura HMAC (`x-signature`) da
Meta/Mercado Pago antes de processar qualquer notificação de pagamento —
e a suíte de testes cobre isso sem precisar de uma credencial de produção
de verdade.
