# Referência Prática: Receitas de Motion Design (GPU-Only, Scroll-Driven, View Transitions & FLIP)

> Complemento técnico de [`SKILL.md`](../SKILL.md) com implementações prontas, 60/120 FPS e 100% seguras para `prefers-reduced-motion`.

---

## 1. Tokens de Motion & Safe Fallback (`prefers-reduced-motion`)

```css
:root {
  --motion-instant: 100ms;
  --motion-fast: 160ms;
  --motion-base: 240ms;
  --motion-slow: 420ms;

  --ease-standard: cubic-bezier(0.2, 0, 0, 1);
  --ease-enter: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-exit: cubic-bezier(0.4, 0, 1, 1);
  --ease-spring-like: cubic-bezier(0.34, 1.56, 0.64, 1);
}

/* Micro-interação tátil em botões */
.btn-tactile {
  transition:
    transform var(--motion-instant) var(--ease-standard),
    background-color var(--motion-fast) var(--ease-standard),
    border-color var(--motion-fast) var(--ease-standard);
}

.btn-tactile:active:not(:disabled) {
  transform: scale(0.97);
}

@media (prefers-reduced-motion: reduce) {
  :root {
    --motion-instant: 1ms;
    --motion-fast: 1ms;
    --motion-base: 1ms;
    --motion-slow: 1ms;
  }
}
```

---

## 2. Entrada Escalonada (Stagger Com Teto Máximo)

```css
.stagger-item {
  opacity: 0;
  transform: translateY(14px);
  animation: fade-slide-up var(--motion-slow) var(--ease-enter) forwards;
  /* Teto de 320ms impede esperas longas em listas grandes */
  animation-delay: min(calc(var(--i, 0) * 45ms), 320ms);
}

@keyframes fade-slide-up {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  .stagger-item {
    opacity: 1;
    transform: none;
    animation: none;
  }
}
```

---

## 3. Scroll-Driven Reveal (CSS Nativo com Progressive Enhancement)

```css
/* Conteúdo permanece 100% visível por padrão se o navegador não suportar */
@media (prefers-reduced-motion: no-preference) {
  @supports (animation-timeline: view()) {
    .reveal-on-scroll {
      animation: scroll-fade-up linear both;
      animation-timeline: view();
      animation-range: entry 0% cover 28%;
    }

    @keyframes scroll-fade-up {
      from {
        opacity: 0;
        transform: translateY(20px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
  }
}
```

---

## 4. View Transitions API com Fallback Seguro

```ts
export function runViewTransition(updateDom: () => void): void {
  const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  const startVT = (document as Document & {
    startViewTransition?: (cb: () => void) => unknown;
  }).startViewTransition;

  if (prefersReduced || typeof startVT !== 'function') {
    updateDom();
    return;
  }
  startVT.call(document, updateDom);
}
```

---

## 5. Técnica FLIP para Reordenação Fluida Sem Layout Thrashing

```ts
export function flipElements(elements: HTMLElement[], mutateLayout: () => void): void {
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    mutateLayout();
    return;
  }

  // First
  const firstRects = new Map(elements.map((el) => [el, el.getBoundingClientRect()]));

  // Last
  mutateLayout();

  // Invert & Play (GPU transform only)
  for (const el of elements) {
    const first = firstRects.get(el);
    if (!first) continue;
    const last = el.getBoundingClientRect();
    const dx = first.left - last.left;
    const dy = first.top - last.top;
    if (dx === 0 && dy === 0) continue;

    el.animate(
      [
        { transform: `translate(${dx}px, ${dy}px)` },
        { transform: 'translate(0, 0)' },
      ],
      { duration: 260, easing: 'cubic-bezier(0.2, 0, 0, 1)' },
    );
  }
}
```

---

## 6. Skeleton Shimmer Econômico (Zero Layout Shift)

```css
.skeleton {
  position: relative;
  overflow: hidden;
  background: rgba(255, 255, 255, 0.06);
  border-radius: 8px;
}

.skeleton::after {
  content: "";
  position: absolute;
  inset: 0;
  transform: translateX(-100%);
  background: linear-gradient(
    90deg,
    transparent 0%,
    rgba(255, 255, 255, 0.08) 50%,
    transparent 100%
  );
  animation: shimmer 1.4s ease-in-out infinite;
}

@keyframes shimmer {
  to { transform: translateX(100%); }
}

@media (prefers-reduced-motion: reduce) {
  .skeleton::after {
    animation: none;
  }
}
```
