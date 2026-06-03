---
description: Gera uma landing page completa, bonita e responsiva para um negócio local
argument-hint: [nome, ramo, cidade, WhatsApp, endereço...]
---
Invoque a skill **gerar-site** para criar uma landing page completa para o negócio a seguir.

Dados informados pelo usuário: $ARGUMENTS

Se faltar algo essencial (nome, ramo/categoria, cidade, WhatsApp, endereço), pergunte antes de gerar.
Aplique o design system da skill **landing-page-designer** — base premium fixa, **identidade própria por
cliente** (espelhe a marca existente se houver; senão crie uma identidade distinta, sem paleta genérica).

Entregue um `index.html` self-contained (CSS/JS inline, no máximo 1 `<link>` do Google Fonts com fallback),
responsivo (ótimo a 360px e 1440px), com: **um único `<h1>`**, `<title>`/meta description/viewport, JSON-LD
**LocalBusiness** + **FAQPage** preenchidos, e **≥3 CTAs de WhatsApp** (`https://wa.me/<numero>` com o número
real) incluindo o botão flutuante. Conteúdo real em PT-BR.

Salve em `sites/<slug>/index.html` (slug do nome). Depois, ofereça abrir/preview e revise o checklist de
requisitos (título, meta, viewport, 1 h1, LocalBusiness, FAQPage, ≥3 wa.me, responsivo a 360px).
