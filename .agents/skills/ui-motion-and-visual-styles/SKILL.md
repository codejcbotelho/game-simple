---
name: ui-motion-and-visual-styles
description: >-
  Use when designing or implementing UI motion design, micro-interactions, choreography,
  scroll-driven animations, View Transitions, FLIP animations, spring physics, or modern
  visual surface styles including Grainy Gradients (mesh + film grain noise), modern oklch
  gradients/degrades, Flat / Flat 2.0 (Executive & Sharp), Glassmorphism, Bento Grids,
  and dark atmospheric lighting with prefers-reduced-motion accessibility.
---

# ✨ Skill: Motion Design & Modern Visual Styles (Grainy Gradient, Flat, Degradês & Craft)

> **Propósito:** Elevar o acabamento estético e cinético de sites, sistemas Web, apps Mobile e HUDs/menus de jogos combinando **engenharia de Motion Design** (coreografia intencional, curvas naturais, física de mola, 60/120 FPS na GPU e respeito a `prefers-reduced-motion`) com **direção de arte e superfícies modernas** (**Grainy Gradient**, **Degradês em `oklch`**, **Flat / Executive & Sharp**, **Glassmorphism**, **Bento Grids** e **Dark Atmospheric**).
> **Contexto do Projeto:** Respeite sempre a identidade visual documentada em `.agents/rules/ui-and-tokens.md` e os critérios de acessibilidade WCAG 2.2 AA em `cx-ui-ux/SKILL.md`. Jamais sacrifique contraste ou legibilidade por estética.
> **Referências Práticas (Código Pronto):**
> - [references/visual-styles-recipes.md](./references/visual-styles-recipes.md) — Receitas prontas em CSS/SVG para **Grainy Gradient** (mesh `oklch` + ruído fractal leve), **borda degradê animada (`@property`)**, **scrim cinematográfico**, **Flat 2.0**, **Glassmorphism acessível** e **Bento Grid com spotlight**.
> - [references/motion-recipes.md](./references/motion-recipes.md) — Tokens de duração/easing, **Scroll-Driven Animations** com fallback, **stagger com teto**, **View Transitions API**, **FLIP** e micro-interações táteis.

---

## 🎬 1. Engenharia de Motion Design (Coreografia Intencional)

Motion bom **orienta, conecta estados e dá resposta tátil** — nunca atrasa o usuário nem distrai a leitura.

### 1.1 Escala Calibrada de Durações & Curvas (Easing)

| Camada | Duração | Curva Recomendada | Uso Típico |
|---|---:|---|---|
| **Micro-feedback** | `80–150ms` | `cubic-bezier(0.2, 0, 0, 1)` | Hover, press (`scale(0.98)`), toggle, checkbox, foco |
| **Transição pequena** | `150–220ms` | `cubic-bezier(0.2, 0, 0, 1)` | Dropdowns, tooltips, abas, toasts, badges |
| **Transição média** | `220–320ms` | Entrada: `cubic-bezier(0.16, 1, 0.3, 1)` / Saída: `cubic-bezier(0.4, 0, 1, 1)` | Modais, drawers, sidebars, accordions |
| **Coreografia expressiva** | `350–600ms` | `cubic-bezier(0.22, 1, 0.36, 1)` ou Spring | Hero reveal, transição de página, entrada escalonada |

- **Regra de Ouro das Curvas:**
  - **Entradas** usam *ease-out* (chegam rápido e desaceleram suavemente — sensação de responsividade).
  - **Saídas** usam *ease-in* e são ~20–30% mais rápidas que entradas (saem do caminho sem atrasar).
  - **Nunca use `linear`** em elementos de UI (parece mecânico/robótico) — reserve `linear` apenas para rotações contínuas (spinners, marquees) ou progresso vinculado diretamente ao scroll.
  - **Stagger (Escalonamento):** Use atraso curto (`30–60ms` por item) com **teto máximo** (`min(i * 45ms, 320ms)`) para listas longas nunca deixarem o usuário esperando!

### 1.2 Performance 60/120 FPS & APIs Modernas
1. **Regra GPU-Only:** Anime **exclusivamente** propriedades compostas na GPU (`transform`, `opacity`, `clip-path`). Evite animar `width`, `height`, `top`, `left`, `margin` ou `box-shadow` pesadas em loop (causam *layout thrashing* e *jank*).
2. **Scroll-Driven Animations (Zero JS Jank):** Use `animation-timeline: view()` / `scroll()` dentro de `@supports (animation-timeline: view())` com fallback via `IntersectionObserver` (`once: true`).
3. **View Transitions API:** Em mudanças de estado/página ou filtros de galeria, use `document.startViewTransition(() => updateDOM())` com fallback direto quando o navegador não suportar.
4. **Técnica FLIP (First, Last, Invert, Play):** Para reordenações de cards, filtros de grid ou indicadores deslizantes de abas sem animar `width`/`left`.
5. **Física de Mola (*Springs*):** Em gestos arrastáveis (bottom sheets, swipe cards, mobile com `react-native-reanimated`), prefira molas (`stiffness`, `damping`, `mass`) interrompíveis naturalmente quando o usuário reverte o gesto no meio.

### 1.3 Acessibilidade de Movimento (Obrigatória)
- Respeite sempre `@media (prefers-reduced-motion: reduce)`: substitua deslocamentos espaciais, zooms e parallax por transições curtas de `opacity` ou estado instantâneo.
- **Armadilha clássica:** Nunca deixe conteúdo invisível (`opacity: 0`) preso em animações de scroll quando `prefers-reduced-motion: reduce` estiver ativo ou se o JS falhar!

---

## 🎨 2. Direção de Arte & Estilos Visuais Modernos

Escolha **uma estética principal coerente** por projeto (evite misturar estilos conflitantes na mesma tela):

### 2.1 Grainy Gradient (Degradê Granulado / Mesh + Film Grain)
Estética editorial e contemporânea que une profundidade cromática orgânica com textura analógica de filme:
- **Anatomia Profissional:**
  1. **Base cromática orgânica:** 2 a 4 `radial-gradient` sobrepostos (ou mesh gradient) interpolados no espaço **`in oklch`** para transições vibrantes sem zonas cinzentas mortas.
  2. **Camada de grão sutil (Noise Overlay):** Pseudo-elemento `::after` (`pointer-events: none`) usando SVG inline `<feTurbulence type="fractalNoise" baseFrequency="0.8" numOctaves="3">` em data-URI com `mix-blend-mode: overlay` (ou `soft-light`) e **`opacity: 0.05–0.12`**.
  3. **Dica Crítica de Performance:** Use um tile SVG pequeno repetido (`background-size: 180px 180px`) em vez de aplicar `filter: url(#noise)` em containers grandes roláveis — evita re-rasterização pesada em Safari/mobile!
- **Onde brilha:** Heros de SaaS, landing pages criativas, portfólios modernos, plataformas de música/arte e banners editoriais.

### 2.2 Degradês Modernos (`oklch`, Mesh, Conic, Scrim & Border Glow)
- **Sempre interpole em `oklch` / `oklab`** (`linear-gradient(135deg in oklch, #ff6b00, #3b82f6)`) quando cruzar matizes distantes — no sRGB clássico o meio do degradê fica lamacento/acinzentado.
- **Anti-Banding em Temas Escuros:** Monitores de 8 bits exibem faixas visíveis (*banding*) em degradês escuros longos; uma camada de ruído/grain de `2–4%` elimina completamente o artefato.
- **Scrims Suaves Sobre Fotos/Posters:** Para texto sobre banners/capas, use degradês multi-stop em curva suave (eased gradient: `0%`, `35%`, `70%`, `100%`) em vez de linear abrupto — preserva a beleza da imagem e garante contraste WCAG `>= 4.5:1`.
- **Bordas Degradê & Spotlight:** Combine `background: linear-gradient(...) padding-box, conic-gradient(...) border-box` com `@property --angle` para bordas iluminadas discretas em cards em destaque (sem exagero visual).

### 2.3 Flat Design & Flat 2.0 ("Executive & Sharp" / Swiss Grid)
- **Anatomia Profissional:** Geometria limpa (`--radius: 0px` ou raios mínimos consistentes), zero sombras difusas pesadas ou relevos artificiais; hierarquia construída por **tipografia forte, alinhamento de grid suíço, espaço negativo generoso, bordas finas `1px` e blocos sólidos de alto contraste**.
- **Ícones:** Exclusivamente SVGs flat monocromáticos de espessura de traço uniforme (`stroke-width: 1.5px–2px`).
- **Onde brilha:** Portfólios executivos, sistemas financeiros/corporativos, documentação técnica, ferramentas de produtividade e UIs editoriais sóbrias.

### 2.4 Glassmorphism & Superfícies Translúcidas (Com Rigor de Contraste)
- **Anatomia:** `backdrop-filter: blur(14px) saturate(150%)`, preenchimento translúcido (`color-mix(in srgb, var(--bg-surface) 72%, transparent)`), borda especular fina (`1px solid rgba(255, 255, 255, 0.12)`).
- **Guardrails Obrigatórios:**
  - Sempre valide contraste de texto `>= 4.5:1` sobre o pior cenário possível do fundo.
  - Forneça fallback sólido via `@supports not (backdrop-filter: blur(1px))`.
  - Nunca empilhe mais de 2 camadas com `backdrop-filter` simultâneo (derruba FPS em GPUs integradas/mobile).

### 2.5 Dark Atmospheric, Bento Grid & Estéticas Expressivas
- **Dark Atmospheric:** Profundidade por **degraus de luminância de superfície** (`#09090b` → `#121216` → `#18181e`) + brilho sutil no topo do card (`box-shadow: inset 0 1px 0 rgba(255,255,255,0.06)`) + aura radial contida atrás de elementos focais.
- **Bento Grid:** Grid modular assimétrico (`grid-template-columns: repeat(12, 1fr)`) combinando 1 card âncora de alto impacto visual com cards secundários concisos e alinhamento óptico impecável.
- **Neo-Brutalism (quando adequado à marca):** Bordas sólidas espessas (`2px–3px`), sombras rígidas sem desfoque (`4px 4px 0 #000`), paletas vibrantes de alto contraste — mantendo 100% de foco por teclado e contraste WCAG.

---

## 📋 3. Checklist Profissional de Motion & Estilo Visual

- [ ] **Propósito do Motion:** Cada animação comunica estado, hierarquia ou feedback (sem atrasar tarefas repetitivas do usuário)?
- [ ] **GPU & Curvas:** Apenas `transform`/`opacity`/`clip-path` animados, sem `linear` em UI e stagger com teto (`<= 320ms`)?
- [ ] **Reduced Motion:** `@media (prefers-reduced-motion: reduce)` testado e garantindo que nenhum conteúdo fique preso invisível?
- [ ] **Qualidade de Degradês & Grain:** Interpolação `in oklch` (sem zona cinza), anti-banding em dark mode e grain em tile leve (sem travar scroll)?
- [ ] **Legibilidade & Contraste:** Texto sobre Grainy Gradients, fotos (scrim) ou Glassmorphism atinge WCAG `>= 4.5:1`?
- [ ] **Consistência Estética:** O projeto mantém uma direção visual coesa (ex: Flat/Sharp, Dark Atmospheric ou Grainy Editorial) sem misturar linguagens conflitantes?
