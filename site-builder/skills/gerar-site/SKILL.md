---
name: gerar-site
description: >-
  Cria/gera uma landing page (site de uma página) COMPLETA e pronta pra mostrar para um negócio local:
  você descreve o negócio e recebe um index.html final — bonito, responsivo, self-contained, com SEO
  local + GEO + CTAs de WhatsApp. USE SEMPRE que pedirem "gera um site", "cria uma landing", "faz um site
  pro [negócio]", "monta uma página pra [empresa]", "preciso de um site pra minha [barbearia/clínica/loja]",
  ou quiserem um site pronto pra restaurante, advocacia, estética, oficina, academia etc. — mesmo sem
  dizer "landing page". Aplica o design system da skill landing-page-designer. Para criar UM site sob demanda.
---

# gerar-site — criar uma landing page completa

Produz um **site final, bonito e pronto pra mostrar** para um negócio local: um `index.html`
self-contained (CSS/JS inline), responsivo, premium e focado em conversão pelo WhatsApp. Qualquer nicho
(restaurante, advocacia, estética, oficina, clínica, academia, etc.).

## Workflow

1. **Junte os dados do negócio.** Se faltar algo essencial, pergunte (ou leia de um `brief.json` se houver):
   - Nome, ramo/categoria, cidade, **WhatsApp** (dígitos com DDI, ex.: `5567...`), endereço, horário.
   - Serviços/diferenciais reais, e a **identidade visual** se existir (logo, cores da marca, site/rede atual).
2. **Aplique a skill `landing-page-designer`** (design system premium): a **base é fixa**, mas a
   **identidade muda por cliente** — espelhe a marca existente (cores/logo/tom) se houver; senão **crie uma
   identidade própria e distinta** (não reutilize paleta genérica; dois negócios do mesmo nicho têm que ficar
   diferentes). Use a direção visual da categoria como ponto de partida e personalize.
3. **Escreva o `index.html`** atendendo TODOS os requisitos:
   - `<title>`, `<meta description>`, `<meta viewport>`, charset; **um único `<h1>`**.
   - JSON-LD **LocalBusiness** (NAP + areaServed=cidade) + **FAQPage** (4–6 Q&A = mesmas perguntas da FAQ visível).
   - **≥3 CTAs de WhatsApp** `https://wa.me/<numero>` (número real) + botão flutuante.
   - Self-contained: CSS/JS inline, no máximo **1 `<link>` do Google Fonts** (com fallback de sistema). Sem outros arquivos.
   - Conteúdo real em PT-BR (sem lorem ipsum, sem `{{placeholders}}`), animações de scroll-reveal, nav fixa +
     hamburger, cards com hover, responsivo (ótimo a 360px e 1440px), acessível (contraste AA, foco visível).
4. **Salve** em `sites/<slug>/index.html` (slug do nome, relativo à pasta atual) — ou no caminho que o usuário pedir.
5. **Mostre o resultado:** ofereça abrir no navegador ou subir um preview local
   (`python -m http.server` na pasta do site). Antes de entregar, revise este **checklist**:
   `<title>` ✓ · meta description ✓ · viewport ✓ · **um** `<h1>` ✓ · JSON-LD LocalBusiness ✓ · JSON-LD FAQPage ✓ ·
   ≥3 links `wa.me` ✓ · responsivo sem scroll horizontal a 360px ✓ · identidade distinta do cliente ✓.

## Notas
- Pode gerar **variações por ângulo**: Confiança/Autoridade, Oferta/Urgência, WhatsApp-first.
- Para gerar **em lote a partir de uma planilha de leads**, isso é um pipeline à parte — esta skill cria/ajusta **um** site sob demanda.
