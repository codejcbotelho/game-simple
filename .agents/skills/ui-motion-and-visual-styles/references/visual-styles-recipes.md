# Referência Prática: Receitas de Estilos Visuais (Grainy Gradient, Degradês `oklch`, Flat, Glass & Bento)

> Complemento técnico de [`SKILL.md`](../SKILL.md) com CSS/SVG pronto para produção, leve na GPU e acessível.

---

## 1. Grainy Gradient (Mesh `oklch` + Ruído Fractal Leve Sem Imagens Externas)

```css
.hero-grainy {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  background-color: #0b0d14;
  background-image:
    radial-gradient(at 18% 22%, oklch(62% 0.22 35 / 0.55) 0px, transparent 52%),
    radial-gradient(at 82% 18%, oklch(56% 0.21 285 / 0.50) 0px, transparent 50%),
    radial-gradient(at 52% 88%, oklch(58% 0.18 205 / 0.42) 0px, transparent 55%);
}

/* Camada de grão em tile pequeno (alta performance no scroll e zero banding) */
.hero-grainy::after {
  content: "";
  position: absolute;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  opacity: 0.08;
  mix-blend-mode: overlay;
  background-repeat: repeat;
  background-size: 180px 180px;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}

.hero-grainy > * {
  position: relative;
  z-index: 1;
}
```

---

## 2. Degradês Vibrantes em `oklch` & Texto em Degradê

```css
/* Sem "zona cinza morta" entre matizes opostos */
.gradient-brand {
  background: linear-gradient(135deg in oklch, #ff6b00 0%, #e11d48 52%, #6366f1 100%);
}

/* Título com degradê e fallback legível */
.text-gradient {
  color: #f4f4f6;
  background: linear-gradient(100deg in oklch, #ffffff 15%, #ffb067 65%, #ff6b00 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}
```

---

## 3. Borda Degradê Animada com `@property` (Leve e Discreta)

```css
@property --border-angle {
  syntax: "<angle>";
  initial-value: 0deg;
  inherits: false;
}

.card-gradient-border {
  border: 1px solid transparent;
  border-radius: 14px;
  background:
    linear-gradient(var(--bg-card, #14161d), var(--bg-card, #14161d)) padding-box,
    conic-gradient(
      from var(--border-angle),
      rgba(255, 255, 255, 0.08) 0deg,
      rgba(255, 107, 0, 0.75) 60deg,
      rgba(255, 255, 255, 0.08) 140deg,
      rgba(255, 255, 255, 0.08) 360deg
    ) border-box;
  animation: spin-border 8s linear infinite;
}

@keyframes spin-border {
  to { --border-angle: 360deg; }
}

@media (prefers-reduced-motion: reduce) {
  .card-gradient-border {
    animation: none;
  }
}
```

---

## 4. Scrim Cinematográfico Multi-Stop (Texto Legível Sobre Fotos/Posters)

```css
/* Curva suave evita a "faixa dura" de um gradiente linear de 2 paradas */
.media-scrim::after {
  content: "";
  position: absolute;
  inset: 0;
  pointer-events: none;
  background: linear-gradient(
    to top,
    rgba(8, 9, 12, 0.92) 0%,
    rgba(8, 9, 12, 0.74) 24%,
    rgba(8, 9, 12, 0.36) 52%,
    rgba(8, 9, 12, 0.08) 78%,
    rgba(8, 9, 12, 0) 100%
  );
}
```

---

## 5. Flat 2.0 / Executive & Sharp (Geometria Cirúrgica)

```css
.theme-flat-sharp {
  --bg-canvas: #09090b;
  --bg-surface: #111114;
  --bg-card: #15151a;
  --border-hairline: #24242b;
  --border-active: #52525b;
  --text-primary: #f4f4f6;
  --text-secondary: #a1a1aa;
  --radius: 0px;
}

.flat-card {
  background: var(--bg-card);
  border: 1px solid var(--border-hairline);
  border-radius: var(--radius);
  box-shadow: none;
  transition: border-color 150ms cubic-bezier(0.2, 0, 0, 1), background-color 150ms cubic-bezier(0.2, 0, 0, 1);
}

.flat-card:hover {
  border-color: var(--border-active);
}
```

---

## 6. Glassmorphism Acessível (Com Fallback `@supports`)

```css
.glass-panel {
  /* Fallback sólido seguro */
  background: rgba(18, 20, 28, 0.92);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08);
  border-radius: 16px;
}

@supports (backdrop-filter: blur(1px)) {
  .glass-panel {
    background: rgba(18, 20, 28, 0.68);
    backdrop-filter: blur(16px) saturate(150%);
    -webkit-backdrop-filter: blur(16px) saturate(150%);
  }
}
```

---

## 7. Bento Grid Responsivo + Elevação Tonal Dark

```css
.bento-grid {
  display: grid;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  gap: 16px;
}

.bento-card {
  grid-column: span 4;
  background: #14161d;
  border: 1px solid rgba(255, 255, 255, 0.08);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.06);
  border-radius: 16px;
  padding: 24px;
}

.bento-card--featured {
  grid-column: span 8;
}

@media (max-width: 900px) {
  .bento-card,
  .bento-card--featured {
    grid-column: span 12;
  }
}
```
