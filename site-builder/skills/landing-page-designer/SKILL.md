---
name: landing-page-designer
description: >-
  Sistema de design para deixar landing pages BONITAS, modernas e 100% responsivas — design tokens,
  tipografia fluida, layout, componentes, animações sutis, 4 direções visuais por nicho e identidade
  própria por cliente. USE SEMPRE que estiver criando, redesenhando ou dando polish numa landing page,
  hero ou site de uma página, ou quando um site gerado precisar parecer premium e converter. Gatilhos:
  "deixa esse site mais bonito", "melhora o design", "redesenha o hero", "que paleta/fonte combina",
  "review this design", "make this landing premium". É a camada de design usada ao construir qualquer
  landing (inclusive pela skill gerar-site). Tudo self-contained (CSS/JS inline).
---

# Landing Page Designer

A design system for producing **premium, modern, conversion-focused landing pages** that look
like they were made by a top studio — while staying **self-contained** (one `index.html`, inline
CSS/JS, no build step) and **fast**. Built from the patterns of high-end references (vibrant
consumer brands, sleek B2B/tech, elegant professional firms, bold editorial agencies).

The output must always also satisfy the project's marketing requirements (see the page brief):
SEO local + GEO, a single `<h1>`, `<title>`/meta/viewport, **LocalBusiness + FAQPage JSON-LD**,
and **WhatsApp click-to-chat CTAs** (`wa.me/<number>`). Beauty AND those requirements — never
trade one for the other.

---

## The quality bar (non-negotiable craft rules)

1. **Generous whitespace + rhythm.** Sections breathe. Vertical padding scales with the viewport.
   Centered content in a `--container` (≈1180px). Never edge-to-edge text.
2. **Big, confident typography.** A large hero headline (clamp up to ~3.5–4.5rem), a clear type
   scale, tight line-height on display, comfortable on body. One display/heading font + one body font.
3. **A real color system, not random colors.** Pick ONE visual direction (below) by the business
   niche. 1 brand color + 1 accent + neutrals. Use tints/shades, not new hues.
4. **Depth, gently.** Soft shadows, subtle borders, rounded corners. Avoid heavy/box-shadowy 2010s look.
5. **Tasteful motion.** Scroll-reveal (fade/slide-up), hover lift on cards/buttons, sticky nav that
   gains a background on scroll, smooth anchor scrolling. Subtle, never flashy. Respect
   `prefers-reduced-motion`.
6. **Mobile-first & flawless responsive.** Looks great at 360px and 1440px. No horizontal scroll.
   Touch targets ≥44px. Fluid type/space via `clamp()`. Test the hamburger menu.
7. **Conversion-first.** WhatsApp CTA visible in the hero, repeated through the page, plus a fixed
   floating WhatsApp button. Clear value prop above the fold. Trust signals (rating, reviews,
   testimonials, "X anos", guarantees).
8. **Accessible.** Contrast ≥ AA, visible focus states, semantic HTML (`header/nav/main/section/footer`),
   `alt` on images, labels on inputs.

---

## Design tokens (drop these in `:root`, then theme per direction)

```css
:root{
  /* COLOR — overwrite brand/accent per the chosen visual direction */
  --brand:#0f766e; --brand-600:#0b5b54; --brand-50:#e9f6f4;
  --accent:#f59e0b;
  --ink:#11201e; --muted:#5b6b69; --bg:#ffffff; --surface:#f5f9f8; --line:#e6efed;
  --on-brand:#ffffff;

  /* TYPE — fluid scale (min, fluid, max) */
  --font-display:'Plus Jakarta Sans', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
  --font-body:   system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  --fs-xs:clamp(.78rem,.75rem+.15vw,.86rem);
  --fs-sm:clamp(.9rem,.86rem+.2vw,1rem);
  --fs-base:clamp(1rem,.96rem+.25vw,1.13rem);
  --fs-lg:clamp(1.2rem,1.1rem+.5vw,1.5rem);
  --fs-xl:clamp(1.5rem,1.25rem+1.2vw,2.25rem);
  --fs-2xl:clamp(2rem,1.5rem+2.4vw,3.25rem);
  --fs-hero:clamp(2.4rem,1.6rem+4vw,4.5rem);

  /* SPACE — fluid section rhythm */
  --space-sm:clamp(.75rem,.6rem+.6vw,1rem);
  --space-md:clamp(1.25rem,1rem+1vw,2rem);
  --space-lg:clamp(2rem,1.4rem+2.5vw,3.5rem);
  --section:clamp(3.5rem,2.5rem+4vw,7rem);
  --container:1180px;

  --radius:18px; --radius-sm:12px; --pill:999px;
  --shadow-sm:0 1px 2px rgba(16,32,30,.06),0 1px 3px rgba(16,32,30,.05);
  --shadow-md:0 10px 30px -12px rgba(16,32,30,.18);
  --shadow-lg:0 30px 60px -20px rgba(16,32,30,.28);
  --ease:.35s cubic-bezier(.4,0,.2,1);
}
* { box-sizing:border-box }
body{ margin:0; font-family:var(--font-body); color:var(--ink); background:var(--bg);
  font-size:var(--fs-base); line-height:1.6; -webkit-font-smoothing:antialiased }
h1,h2,h3{ font-family:var(--font-display); line-height:1.08; letter-spacing:-.02em; font-weight:800 }
.container{ width:100%; max-width:var(--container); margin-inline:auto; padding-inline:clamp(1rem,4vw,2rem) }
section{ padding-block:var(--section) }
```

**Fonts:** prefer a tasteful Google Font for the *display* face (loaded via one `<link>`), with a
robust system fallback so it still looks right offline. Body can stay on the system stack for speed.
Good display picks: *Plus Jakarta Sans, Sora, Space Grotesk* (modern), *Fraunces, Playfair Display*
(elegant/serif), *Poppins, Nunito* (friendly/rounded).

---

## Identity is per-CLIENT (the most important rule)

The **base is fixed** (layout, components, spacing, motion, responsiveness, the quality bar above). What
**changes for every lead is the IDENTITY — palette, typography, logo treatment and mood — to match each
client's own visual identity.** No two sites should look the same, even in the same niche.

1. **If the client already has a brand** — logo, colors, an existing site or social profile (see
   `identidade_visual` / `site_atual` / `url` in the brief): **mirror it.** Sample their colors, echo their
   typography vibe, respect their logo and tone. The site must feel like *their* brand, polished — not a template.
2. **If there is no existing identity** (lead with no site): **craft a distinct identity for THIS specific
   business** from its name, personality and category. Choose a unique palette + font pairing. Two pet shops,
   two restaurants, two law firms must each look clearly different.

The "visual directions" below are **starting points / inspiration by niche — never fixed templates.** Always
tune the exact brand color, accent and font to the individual client.

## Visual directions (starting points by niche — then personalize to the client)

Each gives a palette + font pairing + mood as a *departure point*. Adapt to the client's real identity.

### A) Vibrante & Acolhedor — *pet shop, restaurante, lanchonete, sorveteria, beleza/estética, academia, infantil, eventos*
Warm, energetic, friendly. Saturated brand + playful accent, rounded shapes, soft gradients, lots of
personality. Fonts: **Poppins/Nunito** display.
```
--brand:#ff6b4a; --brand-600:#e34e2e; --accent:#16b8a6; --surface:#fff7f3; --ink:#241a16;
   (alt pet/saúde: --brand:#16a34a --accent:#f59e0b ; alt beleza: --brand:#e11d8f --accent:#7c3aed)
```
Hero: gradient or warm photo, big rounded CTA, emoji/illustration accents OK. Cards with hover-lift.

### B) Elegante & Confiável — *advocacia, contabilidade, clínica/odontologia, imobiliária, consultoria, arquitetura*
Refined, restrained, trustworthy. Deep neutral + a single sophisticated accent (gold/bronze/deep blue).
Serif display optional. Heavy whitespace, thin lines, understated motion, metrics as proof.
```
--brand:#0e2a47; --brand-600:#0a1f36; --accent:#c8a96a; --surface:#f6f7f9; --ink:#16202b; --line:#e4e8ee;
--font-display:'Fraunces', Georgia, serif;
```
Hero: tagline-led, minimal, calm. CTAs solid but not loud. Sections: about, áreas de atuação, equipe, números.

### C) Moderno & Tech / Clean — *tecnologia, automação, oficina/auto, serviços B2B, manutenção, SaaS-like, agências de serviço*
Crisp, blue/teal/indigo, geometric sans, icon-driven, metric-driven, subtle gradients & glassy cards.
```
--brand:#2563eb; --brand-600:#1d4ed8; --accent:#06b6d4; --surface:#f4f7ff; --ink:#0f1b2d;
--font-display:'Space Grotesk', system-ui, sans-serif;
```
Hero: headline + subhead + dual CTA + a clean visual (gradient mesh, inline SVG dashboard/illustration).
Sections: features (icon cards), how-it-works (numbered steps), stats band, depoimentos, FAQ.

### D) Bold & Editorial — *marca premium, criativo, moda, arquitetura de alto padrão, fotografia*
Monochrome high-contrast (near-black `#0d0d0f` + off-white `#f4f2ee`) + ONE vivid accent. Oversized type,
letter-spaced labels, dramatic whitespace, minimal color, big imagery.
```
--brand:#111114; --accent:#ff3d2e; --bg:#f4f2ee; --ink:#111114; --muted:#6b6864; --line:#e2ded7;
--font-display:'Space Grotesk', Arial, sans-serif;
```
Hero: giant headline, tiny uppercase eyebrow, generous margins. Sections feel like an editorial spread.

---

## Page structure (sections, in order)

1. **Sticky nav** — logo (business name), 3–5 anchor links, a WhatsApp button. Transparent over hero,
   gains `--bg` + shadow on scroll. Hamburger on mobile (animated, full-screen or slide panel).
2. **Hero** — eyebrow (categoria · cidade), one `<h1>` (benefit-led), 1–2 line subhead, **primary
   WhatsApp CTA** + secondary anchor CTA, a trust strip (nota/avaliações/anos). Background: themed
   gradient/mesh + optional inline-SVG shape; never a broken external image.
3. **Serviços / Soluções** — 3–6 cards in a responsive grid, each with an **inline SVG icon**, title,
   one line. Hover-lift.
4. **Diferenciais / Por que nós** — alternating feature rows or an icon grid; concrete, local, honest.
5. **Prova social** — rating + review count (from brief if present), 2–3 testimonials (cards with
   stars), and/or a stats band ("+X clientes", "Y anos", "Nota Z").
6. **FAQ** — 4–6 accordion items (details/summary). Visible text MUST mirror the FAQPage JSON-LD.
7. **CTA final / Contato** — strong closing band: headline + WhatsApp CTA + visible NAP
   (nome, endereço, telefone) + an embedded map link/iframe to the address.
8. **Footer** — business name, NAP, hours, social, copyright.
9. **Floating WhatsApp button** — fixed bottom-right, always visible, subtle entrance + pulse.

Include both JSON-LD blocks (LocalBusiness with NAP + areaServed=cidade; FAQPage with the FAQ Q&A).

---

## Component & motion snippets (use/adapt these)

**Button**
```css
.btn{display:inline-flex;align-items:center;gap:.55rem;font-weight:700;font-size:var(--fs-sm);
  padding:.9rem 1.5rem;border-radius:var(--pill);text-decoration:none;border:0;cursor:pointer;
  transition:transform var(--ease),box-shadow var(--ease),background var(--ease)}
.btn-primary{background:var(--brand);color:var(--on-brand);box-shadow:var(--shadow-md)}
.btn-primary:hover{transform:translateY(-2px);box-shadow:var(--shadow-lg)}
.btn-ghost{background:transparent;color:var(--ink);border:1.5px solid var(--line)}
.btn-wa{background:#25d366;color:#fff}            /* WhatsApp green for the click-to-chat CTAs */
```
**Card with hover-lift**
```css
.card{background:var(--bg);border:1px solid var(--line);border-radius:var(--radius);
  padding:clamp(1.25rem,1rem+1vw,1.9rem);box-shadow:var(--shadow-sm);transition:transform var(--ease),box-shadow var(--ease)}
.card:hover{transform:translateY(-6px);box-shadow:var(--shadow-md)}
```
**Scroll-reveal (IntersectionObserver) + reduced motion**
```html
<style>
.reveal{opacity:0;transform:translateY(22px);transition:opacity .7s var(--ease),transform .7s var(--ease)}
.reveal.in{opacity:1;transform:none}
@media (prefers-reduced-motion:reduce){.reveal{opacity:1;transform:none;transition:none}}
</style>
<script>
const io=new IntersectionObserver((es)=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target)}}),{threshold:.12});
document.querySelectorAll('.reveal').forEach((el,i)=>{el.style.transitionDelay=(i%6*60)+'ms';io.observe(el)});
</script>
```
**Sticky nav scroll state**
```js
addEventListener('scroll',()=>document.querySelector('.nav').classList.toggle('scrolled',scrollY>20));
```
**Smooth anchor scroll:** `html{scroll-behavior:smooth}` + `scroll-margin-top` on sections.

**Icons & imagery without real photos:** use **inline SVG** icons (stroke 1.75, `currentColor`) and
**CSS gradients/mesh/blobs** for visual interest. Do NOT rely on external photo URLs that may 404.
If a photo is truly needed, leave a clearly-commented slot the owner can fill later.

---

## Responsive rules
- Mobile-first. Grids: `grid-template-columns:repeat(auto-fit,minmax(min(100%,16rem),1fr))`.
- Breakpoints ~640 / 960 / 1180. Nav collapses to a hamburger < 860px.
- Fluid type/space via `clamp()` everywhere; no fixed px widths on containers.
- Tap targets ≥44px; no horizontal overflow at 360px.

## Accessibility
- Contrast ≥ 4.5:1 for text. Visible `:focus-visible` outlines. Semantic landmarks. `alt`/labels.
- All motion gated by `prefers-reduced-motion`.

## Done checklist (must pass before shipping)
- [ ] One visual direction applied consistently (tokens themed, not random colors).
- [ ] Hero reads in <5s: who, what, where (city), and a WhatsApp CTA.
- [ ] ≥3 WhatsApp CTAs (`wa.me/<digits>`) incl. the floating button; real number from brief.
- [ ] Single `<h1>`, `<title>`, meta description, viewport; LocalBusiness + FAQPage JSON-LD filled.
- [ ] Looks great at 360px and 1440px; no horizontal scroll; hamburger works.
- [ ] Scroll-reveal + hover states present and subtle; reduced-motion respected.
- [ ] Self-contained: one `index.html`, inline CSS/JS, at most one Google Fonts `<link>` with fallback.
- [ ] Copy is in PT-BR, concrete, local, and benefit-led (no lorem ipsum).
```
