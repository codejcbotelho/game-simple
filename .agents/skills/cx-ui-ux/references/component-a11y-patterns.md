# Referência Prática: Padrões de Componentes Acessíveis & Tokens (WAI-ARIA APG / WCAG 2.2 AA)

> Complemento técnico de [`SKILL.md`](../SKILL.md) com blueprints reutilizáveis e prontos para adaptar em qualquer stack Web (Vanilla JS, React, Angular, PHP SSR).

---

## 1. Arquitetura de Tokens em 3 Camadas + Motion Safety

```css
:root {
  color-scheme: dark;

  /* Tier 1: Primitivos (não usar diretamente nos componentes) */
  --palette-gray-950: #0a0b0e;
  --palette-gray-900: #12151b;
  --palette-gray-850: #181c24;
  --palette-gray-700: #2c3340;
  --palette-gray-400: #9aa4b2;
  --palette-gray-50: #f3f6fa;
  --palette-accent-500: #ff6b00;
  --palette-accent-600: #e05e00;
  --palette-red-500: #ef4444;
  --palette-green-500: #22c55e;
  --palette-amber-500: #f59e0b;

  /* Escala espacial 4/8px */
  --space-1: 0.25rem;  /* 4px */
  --space-2: 0.5rem;   /* 8px */
  --space-3: 0.75rem;  /* 12px */
  --space-4: 1rem;     /* 16px */
  --space-6: 1.5rem;   /* 24px */
  --space-8: 2rem;     /* 32px */

  /* Tier 2: Semânticos (consumir nos componentes) */
  --bg-canvas: var(--palette-gray-950);
  --bg-surface: var(--palette-gray-900);
  --bg-elevated: var(--palette-gray-850);
  --border-subtle: var(--palette-gray-700);
  --text-primary: var(--palette-gray-50);
  --text-secondary: var(--palette-gray-400);
  --accent-primary: var(--palette-accent-500);
  --accent-primary-hover: var(--palette-accent-600);
  --status-danger: var(--palette-red-500);
  --status-success: var(--palette-green-500);
  --status-warning: var(--palette-amber-500);

  /* Motion */
  --ease-standard: cubic-bezier(0.2, 0, 0, 1);
  --duration-fast: 150ms;
  --duration-base: 220ms;
}

/* Contraste de foco obrigatório (WCAG 2.2 AA) */
:where(a, button, input, select, textarea, [tabindex]):focus-visible {
  outline: 2px solid var(--accent-primary);
  outline-offset: 2px;
}

/* Alvo mínimo acessível para controles interativos */
.btn,
.icon-btn {
  min-height: 44px;
  min-width: 44px;
}

/* Números tabulares sem jitter horizontal */
.metric-value {
  font-variant-numeric: tabular-nums;
}

/* Respeito obrigatório a usuários sensíveis a movimento */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

---

## 2. Modal Acessível (WAI-ARIA Dialog + Focus Trap & Restore)

```html
<div
  class="modal-overlay"
  role="dialog"
  aria-modal="true"
  aria-labelledby="modal-delete-title"
  aria-describedby="modal-delete-desc"
>
  <div class="modal-card">
    <header class="modal-header">
      <h2 id="modal-delete-title">Excluir registro permanentemente?</h2>
      <button type="button" class="icon-btn" aria-label="Fechar janela">×</button>
    </header>
    <p id="modal-delete-desc">
      Esta ação não pode ser desfeita e removerá os dados associados ao registro.
    </p>
    <footer class="modal-actions">
      <button type="button" class="btn btn-secondary">Cancelar</button>
      <button type="button" class="btn btn-danger">Excluir registro</button>
    </footer>
  </div>
</div>
```

**Regras de comportamento obrigatório do modal:**
1. Salvar `const triggerEl = document.activeElement;` antes de abrir.
2. Mover o foco para o primeiro elemento focável (ou para o botão `Cancelar` em ações destrutivas).
3. Interceptar `Tab` / `Shift+Tab` para ciclar apenas entre elementos focáveis dentro do modal.
4. Fechar em `Escape` ou clique no `.modal-overlay` (quando `event.target === overlay`).
5. Ao fechar, restaurar o foco com `triggerEl?.focus()`.

---

## 3. Campo de Formulário Acessível com Erro Inline

```html
<div class="field">
  <label for="user-email" class="field__label">E-mail corporativo</label>
  <input
    id="user-email"
    name="email"
    type="email"
    inputmode="email"
    autocomplete="email"
    required
    aria-invalid="true"
    aria-describedby="user-email-hint user-email-error"
  />
  <p id="user-email-hint" class="field__hint">
    Usaremos este endereço apenas para avisos da sua conta.
  </p>
  <p id="user-email-error" class="field__error" role="alert">
    Informe um e-mail válido no formato nome@dominio.com.
  </p>
</div>
```

---

## 4. Toast Notification com Live Region & Ação Undo

```html
<div class="toast-region" aria-live="polite" aria-atomic="true">
  <div class="toast toast--success" role="status">
    <span>Item arquivado.</span>
    <button type="button" class="toast__action">Desfazer</button>
    <button type="button" class="icon-btn" aria-label="Dispensar aviso">×</button>
  </div>
</div>
```

- Pausar o auto-dismiss quando o mouse estiver sobre o toast (`hover`) ou quando um botão interno receber foco (`focus-within`).
- Para toasts com ação `"Desfazer"`, manter visível por pelo menos **6–8 segundos**.

---

## 5. Skip Link (Navegação por Teclado)

```html
<a href="#main-content" class="skip-link">Pular para o conteúdo principal</a>
...
<main id="main-content" tabindex="-1">...</main>
```

```css
.skip-link {
  position: absolute;
  top: -100px;
  left: var(--space-4);
  z-index: 1000;
  padding: var(--space-2) var(--space-4);
  background: var(--accent-primary);
  color: #ffffff;
}
.skip-link:focus-visible {
  top: var(--space-4);
}
```
