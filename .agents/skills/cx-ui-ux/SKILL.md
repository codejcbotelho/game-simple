---
name: cx-ui-ux
description: >-
  Use when designing, building, or auditing user interfaces, design systems, 3-tier CSS
  tokens, dark/light themes, UX heuristics (Nielsen, Fitts, Hick, Doherty, Gestalt),
  accessibility (WCAG 2.2 AA & WAI-ARIA APG), form validation, microcopy, responsive
  layouts, custom modals/toasts (zero native alerts), or rich-text editor UX.
---

# 🎨 Skill: Customer Experience (CX), UI/UX & Design Systems

> **Propósito:** Projetar e construir interfaces de nível profissional fundamentadas em **heurísticas consolidadas de UX**, **arquitetura de Design Systems (tokens em 3 camadas)**, **acessibilidade WCAG 2.2 AA / WAI-ARIA APG**, **engenharia de estados completos (zero dead-ends)** e **performance perceptual**, entregando experiências rápidas, previsíveis e sem atrito em Web e Mobile.
> **Contexto do Projeto:** Consulte `.agents/rules/ui-and-tokens.md` e `.agents/ENTRYPOINT.md` do projeto atual para a paleta da marca, tipografia oficial, componentes canônicos e convenção de estilos (ex: Vanilla CSS puro vs SCSS).
> **Referência Prática de Implementação:** Veja [references/component-a11y-patterns.md](./references/component-a11y-patterns.md) para blueprints prontos de Modal com focus trap, Formulário acessível, Toast live region, Tabs com roving tabindex e tokens em 3 camadas.
> **Motion Design & Direção Visual:** Para coreografia avançada de animações (Scroll-Driven, View Transitions, FLIP, Springs) e estilos de superfície (**Grainy Gradient**, **Degradês `oklch`**, **Flat 2.0**, **Glassmorphism**, **Bento Grid**), consulte a skill complementar [`ui-motion-and-visual-styles`](../ui-motion-and-visual-styles/SKILL.md).

---

## 🧠 1. Fundamentos de UX, Heurísticas & Leis Cognitivas

Toda decisão de fluxo, hierarquia ou interação deve respeitar princípios validados de usabilidade:

1. **Heurísticas de Nielsen (Aplicação Prática):**
   - **Visibilidade do status do sistema:** Toda ação gera resposta imediata — `< 100ms` parece instantâneo; `100ms–1s` exige feedback sutil (botão em loading / estado otimista); `> 1s` exige skeleton estrutural ou barra de progresso.
   - **Prevenção de erros antes de mensagens de erro:** Use defaults inteligentes, máscaras/formatadores claros, validação contextual e restrições explícitas para impedir erros evitáveis.
   - **Controle e liberdade do usuário:** Ofereça saída clara (`Cancelar`, `Escape`, voltar) e **Desfazer (Undo)** em ações reversíveis em vez de fluxos destrutivos abruptos.
   - **Reconhecimento em vez de memorização:** Mantenha rótulos visíveis (`<label>`), breadcrumbs, filtros ativos e contexto sempre explícitos — nunca dependa de o usuário lembrar o que digitou após o placeholder desaparecer.
   - **Consistência & Modelos Mentais (Lei de Jakob):** Respeite convenções consolidadas da plataforma (`Escape` fecha modal/popover, `Cmd/Ctrl+K` para busca rápida, ícones reconhecíveis acompanhados de texto quando ambíguos).

2. **Leis de UX & Psicologia Visual:**
   - **Lei de Fitts (Alvos de Toque & Clique):** Garanta área clicável mínima de **44×44px** em mobile/ações primárias (e no mínimo **24×24px** conforme WCAG 2.2 SC 2.5.8). Separe espacialmente ações destrutivas do CTA principal.
   - **Lei de Hick (Redução de Carga Cognitiva):** Evite sobrecarregar a tela com mais de 5–7 opções primárias simultâneas. Aplique **divulgação progressiva (*progressive disclosure*)** — exiba o essencial primeiro e mova opções avançadas para drawers, accordions ou etapas.
   - **Limiar de Doherty (`< 400ms`):** Utilize **Optimistic UI** (com rollback gracioso em erro) em ações frequentes (curtir, favoritar, arquivar) e skeletons que espelhem exatamente a geometria do conteúdo final (CLS ≈ 0).
   - **Princípios da Gestalt & Hierarquia Visual:** Use **proximidade**, **região comum** (cards/superfícies) e **contraste tipográfico** para agrupar informações relacionadas — reduza linhas divisórias excessivas. Defina **um único CTA primário dominante** por seção/viewport.

---

## 🏛️ 2. Arquitetura de Design System & Tokens em 3 Camadas

Adote a taxonomia padrão da indústria (W3C Design Tokens / Material 3 / Primer / Radix):

1. **Camada 1 — Tokens Primitivos (Referência):** Escala bruta de cores, espaçamentos e raios (`--color-neutral-950`, `--space-4`, `--radius-md`). *Nunca referencie primitivos diretamente em componentes de tela.*
2. **Camada 2 — Tokens Semânticos (Alias / Tema):** Expressam intenção (`--bg-canvas`, `--bg-surface`, `--bg-elevated`, `--text-primary`, `--text-secondary`, `--border-subtle`, `--accent-primary`, `--status-success`, `--status-warning`, `--status-danger`). Alternam automaticamente entre temas (`dark`, `light`, `high-contrast`).
3. **Camada 3 — Tokens de Componente (Opcional):** Sobrescritas granulares (`--btn-primary-bg`, `--input-border-focus`, `--card-padding`) apontando sempre para tokens semânticos.

### Disciplina de Tema, Cor & Tipografia
- Declare `color-scheme: dark light;` no `:root` (ou por `[data-theme]`) para harmonizar scrollbars, seletores e controles nativos do navegador.
- Em **Dark Mode**, construa profundidade com **elevação de superfície** (tons progressivamente mais claros para cards/modais) em vez de depender apenas de `box-shadow` pesadas; evite contraste excessivo puro `#000` + `#fff` em leitura longa para reduzir halation/fadiga ocular.
- Respeite `prefers-color-scheme` como padrão inicial e persista a preferência explícita do usuário quando o projeto suportar múltiplos temas.
- **Tipografia & Ritmo:**
  - Escala modular consistente (títulos fluidos com `clamp()` quando aplicável).
  - Largura de linha ideal para leitura densa: **45–75 caracteres** (`max-width: 680px–740px`), `line-height: 1.65–1.8` em corpo editorial e `1.15–1.3` em títulos.
  - Aplique `font-variant-numeric: tabular-nums;` em valores financeiros, tabelas, timers e contadores para eliminar trepidação horizontal.
- **Zero Classes Fictícias:** Jamais introduza classes utilitárias de frameworks não instalados (ex: Tailwind em projeto de Vanilla CSS). Reutilize sempre os componentes canônicos do projeto.

---

## 🚫 3. Regra de Ouro: Zero Diálogos Nativos & Fricção Calibrada

- É **terminantemente proibido** usar `window.alert()`, `window.confirm()` ou `window.prompt()` em fluxos de produto.
- **Fricção Proporcional ao Risco da Ação:**
  1. **Reversível (baixo risco):** Execute imediatamente + exiba **Toast com botão "Desfazer"** (`aria-live="polite"`).
  2. **Risco médio (ex: excluir item):** Modal acessível com verbo específico no CTA (`"Excluir projeto"`, nunca `"Sim"`/`"OK"` genérico).
  3. **Irreversível / alto impacto (ex: apagar conta/tenant):** Modal exigindo digitação de confirmação explícita do nome/identificador.
- **Requisitos Obrigatórios de Modais:**
  - `role="dialog"`, `aria-modal="true"`, `aria-labelledby` (e `aria-describedby` quando houver texto explicativo).
  - Backdrop com `backdrop-filter: blur(8px)`, **focus trap** ativo enquanto aberto, fechamento via `Escape` e clique fora, e **restauração automática do foco** para o botão que abriu o modal ao fechar.

---

## ♿ 4. Acessibilidade Profissional (WCAG 2.2 AA & WAI-ARIA APG)

1. **Perceptível:**
   - **Contraste de Texto:** >= **4.5:1** para texto normal; >= **3:1** para texto grande (>= 24px ou >= 18.66px bold).
   - **Contraste Não-Textual (WCAG 1.4.11):** Ícones funcionais, bordas de inputs, checkboxes e anéis de foco DEVEM ter contraste >= **3:1** contra o fundo adjacente.
   - **Nunca Apenas Cor:** Estados de erro, sucesso, aviso ou gráficos jamais devem depender exclusivamente de cor — combine sempre cor + ícone + rótulo textual/padrão (suporte a daltonismo).

2. **Operável (Teclado & Movimento):**
   - **100% Operável por Teclado:** Fluxo de `Tab`/`Shift+Tab` coerente; `Enter`/`Space` acionam botões; setas + *roving tabindex* em tabs, menus e radio groups.
   - **Foco Visível (`:focus-visible`):** Jamais remova `outline` sem substituto de alto contraste (`outline: 2px solid var(--accent-primary); outline-offset: 2px;`).
   - **Skip Link:** Em páginas com navegação extensa, forneça link `"Pular para o conteúdo principal"` visível ao focar via teclado.
   - **Segurança de Movimento (`prefers-reduced-motion`):** Reduza/desative animações não essenciais, transições longas e parallax quando `@media (prefers-reduced-motion: reduce)` estiver ativo.

3. **Compreensível & Robusto (HTML Semântico Primeiro):**
   - **Primeira Regra do ARIA:** Prefira elementos HTML nativos (`<button type="button">`, `<a href>`, `<dialog>`, `<nav>`, `<main>`, `<header>`, `<footer>`) antes de adicionar `role="..."` em `<div>`/`<span>`.
   - Botões somente com ícone exigem `aria-label` descritivo; imagens informativas exigem `alt` significativo; imagens decorativas usam `alt=""` (ou `aria-hidden="true"` em SVGs decorativos).
   - Regiões dinâmicas: `aria-live="polite"` para toasts/contadores/buscas; `aria-live="assertive"` (`role="alert"`) apenas para falhas críticas imediatas.

---

## 📝 5. Formulários, Validação & UX Writing (Microcopy)

1. **Estratégia "Reward Early, Punish Late":**
   - Não exiba erros agressivos enquanto o usuário ainda digita pela primeira vez. Valide ao perder o foco (`onBlur`) ou no submit; uma vez exibido um erro, revalide em tempo real (`onChange`) para limpar o erro assim que o usuário corrigir.
2. **Anatomia de Campo Acessível:**
   - Sempre associe `<label for="id">` visível (nunca use `placeholder` como substituto de label).
   - Vincule dicas e mensagens de erro via `aria-describedby` e marque o campo inválido com `aria-invalid="true"`.
   - Use atributos semânticos `type` (`email`, `tel`, `url`), `inputmode` (`numeric`, `decimal`) e `autocomplete` (`email`, `current-password`, `new-password`, `name`) para agilizar mobile e gerenciadores de senha.
   - Previna envio duplicado (*double submit*): bloqueie o botão com spinner/texto de progresso durante o envio e preserve os dados preenchidos caso ocorra erro de rede.
3. **UX Writing & Mensagens de Erro Humanas:**
   - Use verbos orientados à ação nos botões (`"Salvar alterações"`, `"Publicar artigo"`).
   - Fórmula de erro eficaz: **O que aconteceu + Como resolver** em linguagem humana (nunca exponha stack traces, códigos crípticos ou culpe o usuário). Ex: *"Não foi possível salvar agora porque a conexão caiu. Suas alterações continuam aqui — tente novamente."*

---

## 📐 6. Layout Responsivo, Matriz de Estados & Performance Perceptual

1. **Layout Resiliente (Mobile-First):**
   - Escala espacial em múltiplos de `4px`/`8px` (`4, 8, 12, 16, 24, 32, 48, 64px`).
   - Utilize `min-width: 0` em filhos Flex/Grid com textos longos para impedir quebra/overflow horizontal (`320px`, `360px`, `375px`, `768px`, `1280px+`).
   - Prefira `100dvh`/`100svh` no lugar de `100vh` em viewports móveis (evita corte pela barra do navegador) e respeite `env(safe-area-inset-*)`.
   - Use Container Queries (`@container`) para componentes verdadeiramente reutilizáveis em sidebars e grids variados.
   - Em editores WYSIWYG/rich-text, intercepte `mousedown` na barra de ferramentas com `event.preventDefault()` para preservar cursor e seleção.

2. **Matriz Completa de Estados (Zero Dead-Ends):**
   Todo componente ou tela interativa deve cobrir explicitamente:
   - **Default / Hover / Focus-Visible / Active / Disabled** *(informando o motivo quando desabilitado)*
   - **Loading** *(skeleton com mesma geometria do conteúdo final)*
   - **Empty** *(explicação clara + CTA principal para sair do estado vazio)*
   - **Partial / Overflow** *(truncamento limpo com `text-overflow: ellipsis` ou expansão controlada)*
   - **Offline / Degraded** *(aviso discreto sem perda de rascunho)*
   - **Error** *(diagnóstico humano + botão de retry)*

3. **Animações Suaves e Econômicas:**
   - Anime apenas propriedades compostas na GPU (`transform`, `opacity`). Evite animar `width`, `height`, `top`, `left` ou `margin` (evita layout thrashing e mantém 60/120 FPS).
   - Durações calibradas: micro-interações `120ms–200ms`, modais/drawers `200ms–300ms` com curva natural (`cubic-bezier(0.2, 0, 0, 1)`).

---

## 📋 7. Checklist Profissional de Validação CX/UI/UX

- [ ] **Design Tokens:** 100% das cores, bordas e superfícies usam tokens semânticos (zero hex hardcoded quebrando temas)?
- [ ] **Zero Alertas Nativos:** Nenhum uso de `alert()`, `confirm()` ou `prompt()`; modais possuem focus trap, `Escape`, backdrop blur e restauração de foco?
- [ ] **WCAG 2.2 AA:** Contraste de texto (>= 4.5:1) e ícones/bordas (>= 3:1), `:focus-visible` visível, alvos >= 44×44px (mobile) / >= 24×24px (desktop) e nunca apenas cor?
- [ ] **Semântica & Teclado:** HTML semântico nativo (`<button>`, `<a>`, `<label>`), `aria-label` em icon-buttons, `aria-live` em toasts e suporte a `prefers-reduced-motion`?
- [ ] **Formulários:** Labels visíveis, validação *reward early, punish late*, `aria-invalid`/`aria-describedby`, `autocomplete` e proteção contra double-submit?
- [ ] **Estados & Responsividade:** Loading (skeleton), Empty (CTA), Error (retry) e Offline tratados; zero overflow horizontal de `360px` a `1440px+`?
- [ ] **Microcopy & Hierarquia:** 1 CTA primário claro por seção, rótulos com verbos específicos e mensagens de erro humanas e acionáveis?
