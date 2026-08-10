# Senior Sistemas — Design System

> Visual + interaction guidelines, tokens, components, and slide templates for **Senior Sistemas**, a Brazilian B2B software company.

---

## 1. Brand context

**Senior Sistemas** (legal name *Senior Sistemas S.A.*) is a Brazilian multinational software company headquartered in Blumenau (SC), founded in 1988. It is one of the largest Brazilian software developers — ranked among the top corporate software vendors in the country — serving 13,000+ clients across logistics, agribusiness, industry, retail, services, construction, and the public sector.

**Tagline / posture:** *"É mais que tecnologia"* — it's more than technology.

**Core product portfolio**

| Product line | What it is |
|---|---|
| **ERP** (senior X / Mega) | Cloud-native ERP — backoffice, industrial, sales, finance |
| **HCM** | Human capital management |
| **TMS** | Transportation management |
| **WMS** | Warehouse management |
| **YMS** | Yard management |
| **RSM** (Acesso & Segurança) | Physical access + security |
| **CRM / Venda+** | Customer relationship + sales |
| **Analytics ERP / SARA** | AI-enabled analytics + virtual assistant |

Senior positions itself around three ideas: **smart technology**, **embedded AI** (agents, SARA assistant, native AI in the core platform), and **sector specialization** (vertical-tuned solutions, not generic ones).

**Surfaces represented in this design system**
- The **2025 corporate slide template** (covered in `slides/`)
- The **`site.senior.com.br` marketing website** (covered in `ui_kits/marketing-site/`)

**Sources used to build this system**
- `uploads/Senior-Sistemas-Logo.png` — full-color logo, transparent PNG (provided)
- The brand-system spec dictated alongside this prompt — extracted from `Template_Senior_2025.pptx` (the PPTX file itself was **not** provided; this system reflects the spec only)
- Public marketing copy from `site.senior.com.br` (ERP, HCM, sector pages)
- Public corporate copy on the company's positioning and history

---

## 2. Content fundamentals

**Language.** Portuguese (Brazilian — pt-BR) is the primary language. An English mirror exists at `/en/`. All sample copy in this system is pt-BR.

**Tone.** Confident, direct, business-outcomes-first. Senior sells to operations leaders, CFOs, RH directors and IT leadership in mid-market and enterprise — copy speaks to *resultados*, *eficiência*, *produtividade*, *controle*, *escalabilidade*.

**Voice characteristics**
- **You-form: "sua empresa", "seu negócio"** — second-person possessive, almost never first person ("nós/nossa") except in the corporate intro ("Somos a Senior").
- **Imperative + benefit pairing.** Headlines pair an action verb with a measurable outcome: *"Transforme a gestão"*, *"Elimine gargalos"*, *"Aumente a produtividade"*, *"Domine cada fase da obra"*.
- **Sector-specific framing.** Never a generic "for everyone" — copy always mentions the segment: agro, indústria, construção, varejo, serviços, logística.
- **Tech credentials surface naturally.** "Cloud native", "100% SaaS", "IA nativa", "LGPD", "multi-tenant", "no-code/low-code" appear in body copy without quotes or apologies — this audience expects them.
- **Numbers as proof.** "+13 mil clientes", "40 anos", "24×7" — concrete numbers do the heavy lifting; few adjectives like "incrível", "revolucionário".
- **No emoji.** Never in headlines or body. Tone is corporate-modern, not playful.

**Casing.** Sentence case for headlines (only the first word and proper nouns capitalized: *"Sistema ERP da Senior"*, not Title Case). Product names use specific casing: **senior X**, **senior X | Backoffice**, **ERP Mega**, **SARA**.

**Capitalization quirks.** Product line names like "senior X" are written **lowercase 'senior'** when used as a product modifier (*"ERP senior X"*); the company name itself is **"Senior"** (capital S). Always check the official product name before writing.

**Sample copy lifted from public pages (style examples)**
> "Tecnologia que conecta processos, antecipa decisões e transforma gestão em vantagem competitiva."

> "Eliminando drasticamente o retrabalho e erros manuais."

> "Mais eficiência na produção: elimine gargalos, reduza desperdícios e tenha controle total com o Senior ERP."

> "Construído sob especialização setorial, não em soluções genéricas."

**CTAs.** Short, action-oriented, often a single verb-phrase: *"Solicite uma proposta"*, *"Quero conhecer"*, *"Quero contato"*, *"Conheça as soluções"*, *"Agende uma demonstração"*.

**Avoid.** Slang, exclamation marks at the end of headlines, hyperbolic adjectives (*revolucionário, incrível*), questions in body copy, casual em-dash asides.

---

## 3. Visual foundations

### Palette

The brand is **teal-led with a navy partner**, accented by a small set of fully-saturated pop colors. Most surfaces are either **white** (content slides, web body) or **teal→navy gradient** (covers, section breaks, section footers).

- **Teal Primary `#00958B`** — dominant brand color. CTAs, KPI fills, charts, link color.
- **Navy Dark `#33466C`** — primary text on white, dark fills, "total" rows in tables.
- **Orange `#FF8200`** — *only* the chevron prefix, callouts, urgency. Never as a large fill.
- **Purple / Pink / Yellow / Mint** — chart series 3–6 only; never as primary surfaces.
- **Gradient: 135°, navy → teal** — the single hero gradient. No purple/blue gradients.

Avoid: bluish-purple gradients, pastel washes, neon greens that aren't `#12F7D1`, mid-grays that aren't on the neutral scale defined in `colors_and_type.css`.

### Typography

- **One family: Aptos.** No display/serif/script secondary. Aptos is Microsoft's 2024 default — a humanist sans with subtle warmth. We substitute with **Inter** as the closest free web equivalent (Inter is loaded automatically by `colors_and_type.css`); see Caveats below.
- **Big numerals** are a recurring motif (60–140pt for KPIs and highlight slides).
- **Bold** for titles and KPI numbers; **Regular** everywhere else. We rarely use Light or Italic.
- Letter-spacing is essentially neutral; only ALL-CAPS eyebrows widen tracking (`0.08em`).

### Backgrounds, fills, surfaces

- **Two surface families**:
  1. **Light** — white or `--neutral-50` page; navy text; teal accents.
  2. **Dark** — solid navy *or* navy→teal gradient; white text; orange chevrons; teal-light secondary text.
- No glassmorphism, no heavy blurs, no decorative photography behind body copy.
- **Image treatments**: photos sit **flush** with a slide edge (left or right half), or **full-bleed** with a teal/navy gradient overlay (`--gradient-image-overlay`) when text is laid over them. Soft 8–12px corner rounding on photo cards.
- **Decorative motifs** (used sparingly):
  - **Chevron stack** — repeated `‹‹‹` or `›››` in the upper-right corner of dark slides, low opacity.
  - **Dot grid** — `--senior-teal-light` dots at ~20% opacity in corners of light slides.

### Hover, press, focus

- **Hover (buttons/links):** the teal-fill button darkens to `--teal-600`; teal text-links underline; cards lift `2px` with `--shadow-md`.
- **Press:** `transform: translateY(1px)`, fill drops one more step (`--teal-700`).
- **Focus:** 2px outline in `--senior-teal` offset by 2px. Never remove focus rings.

### Borders, shadows, elevation

- **Radii**: `4px` for inputs and buttons, `8px` for cards, `12px` for hero/feature cards, `999px` for pill tags. No fully sharp 0px corners except for table edges and dividers.
- **Shadows** are subtle and cool-toned (rgba on navy black). The brand favors thin separator lines (`1px solid var(--border-1)`) over heavy shadows. The `--shadow-brand` glow is reserved for the primary CTA on light backgrounds.

### Animation

- **Easing:** `cubic-bezier(0.2, 0.8, 0.2, 1)` (smooth ease-out).
- **Duration:** 150–250ms for micro-interactions, 300–400ms for page-level transitions.
- **No bounces, no springy overshoot** — Senior is corporate, not playful.
- **Slide deck builds:** simple fades; the chevron prefix may slide in 100ms before the title.

### Layout rules

- **Web container max width:** 1200px, centered, 24px gutter on mobile.
- **Slide canvas:** 1280×720 with **64px** horizontal pad and **56px** vertical pad.
- **Logo lives top-left** on dark/cover slides, top-right on content slides, always at ~32px high.
- **Footer band** on web pages: navy gradient, white text, three-column layout.
- **Grid:** 12-column on web; 8-column with 16px gutter on slides.

### Transparency, blur

- Used **only** for image overlays (the gradient overlay on hero photos) and the rare "soft chevron pattern" in corners. Never on UI chrome — buttons, cards, modals are opaque.

---

## 4. Iconography

**Style:** **Outline / linear**, ~1.5–2px stroke, square or rounded line caps, no fills. The PPTX template uses iconography in this style for service categories: shield, chart, clock, gear, calculator, smartphone, laptop, person, warehouse, tractor, map-pin.

**Color usage**
- On light surfaces: stroke `--senior-teal` (`#00958B`)
- On dark surfaces (gradient/navy): stroke white (`#FFFFFF`)
- Never multicolor; never gradient-stroked

**Sources used in this system.** No first-party Senior icon font/sprite was provided. We default to **Lucide** (CDN: `lucide-static`) — outline, 1.5px stroke, geometric humanist style — which is the closest free match to the template's iconography. Where a specific icon is needed (`tractor`, `warehouse`, `truck`, `factory`, `shield`, `bar-chart-3`, `clock`, `settings`, `calculator`, `smartphone`, `laptop`, `user`, `map-pin`), we reference Lucide directly. **This is a substitution and should be flagged for design review** — see Caveats.

**Emoji.** Not used.

**Unicode chevrons** (`‹` `›` `«` `»`) **are part of the brand**. They appear:
- As the title prefix (`‹` in `--senior-orange`)
- As nav arrows on slide edges
- Repeated as a decorative texture in the corner of dark slides

These are deliberately retained as text glyphs (Aptos/Inter renders them well), not converted to SVG.

**Logo files**
- `assets/logo-senior-color.png` — full-color teal logo on transparent (provided)
- `assets/logo-senior-white.svg` — white version for dark backgrounds (synthesized as a wordmark fallback; replace with the official version if available)

---

## 5. Index — what's in this folder

**Root**
- `README.md` — this file
- `colors_and_type.css` — all CSS variables (color, type, spacing, radii, shadows)
- `SKILL.md` — Agent Skill manifest (use this skill from Claude Code)

**Folders**
- `assets/` — logos, icon notes, brand imagery
- `fonts/` — webfonts (currently empty; Inter is loaded from Google Fonts as the Aptos substitute)
- `preview/` — Design System tab cards (~700×N each; see `preview/index.html` for an inline tour)
- `slides/` — sample slide templates rendered as 1280×720 HTML files (cover, agenda, section-break, big-number, quote, KPI, closing, etc.)
- `ui_kits/marketing-site/` — UI kit recreating the public `site.senior.com.br` marketing site, with a `index.html` clickable demo and JSX components

**Quick links**
- Design tokens → `colors_and_type.css`
- Slide template gallery → `slides/index.html`
- Marketing site demo → `ui_kits/marketing-site/index.html`

---

## 6. Caveats / known substitutions

1. **Aptos → Inter.** The official Aptos font files were not provided; Inter is used as a humanist-sans substitute. **Action requested:** drop `Aptos-Regular.woff2` / `Aptos-Bold.woff2` (or licensed equivalents) into `fonts/` and uncomment the `@font-face` block in `colors_and_type.css`.
2. **Iconography → Lucide.** No first-party icon set was provided; Lucide is the closest open-source linear-icon family. **Action requested:** if Senior has an internal icon library or licensed family (e.g. Phosphor, Material Symbols), share it and we will swap.
3. **PPTX file not attached.** Layouts are reconstructed from the spec only; sample slides aim for fidelity but the original `Template_Senior_2025.pptx` would let us match exact spacing, motif placement, and chart styling.
4. **Photography.** No brand photo library was provided; sample slides + the marketing kit use neutral placeholders with the brand gradient overlay.
5. **Logo white version.** Only the color logo was provided; the white version is a synthesized wordmark. Replace with the official asset when available.
