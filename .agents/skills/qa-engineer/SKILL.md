---
name: qa-engineer
description: >-
  Use when designing test strategies (Test Pyramid/Trophy), validating implementations
  against specs (Spec Match), running unit, integration, contract, regression, boundary,
  concurrency, accessibility, cross-platform, or game QA checks, acting as a non-negotiable
  blocking quality gate, or filing structured QA bug reports and sign-off checklists.
---

# 🧪 Skill: Quality Assurance (QA Engineer & Test Architect)

> **Propósito:** Garantir qualidade previsível e zero regressões em sistemas Web, APIs, Mobile e Jogos Multiplataforma usando a **Pirâmide/Troféu de Testes**, técnicas formais de design de casos de teste (*Boundary Value Analysis*, *Equivalence Partitioning*, testes negativos/concorrência) e atuação rigorosa como **portão de bloqueio inegociável** antes de qualquer entrega ou deploy.
> **Contexto do Projeto:** Consulte `.agents/ENTRYPOINT.md`, `.agents/specs/` e `.agents/skills/test-runner/SKILL.md` do projeto atual para comandos reais de execução, contas de teste local e invariantes do domínio.

---

## 🎯 1. Estratégia de Testes (Pirâmide & Troféu de Testes)

Distribua testes de forma inteligente — rápidos na base, cirúrgicos no topo:

1. **Análise Estática & Sintaxe (segundos):** `tsc --noEmit`, `php -l`, `py_compile`, `phpstan`, linters.
2. **Testes Unitários (base rápida — milissegundos):** Regras de negócio puras, validadores Pydantic/DTOs, cálculos financeiros (`DECIMAL`), física determinística de jogos, sanitizadores e parsers.
3. **Testes de Integração & Contrato (camada mais valiosa):** Rotas FastAPI (`pytest` + `httpx.AsyncClient`), repositórios PHP/SQLite, contratos `client <-> server` (Socket.IO / REST), migrações aditivas e isolamento multitenant/RBAC.
4. **Testes E2E & Regressivos (fluxos críticos):** Autenticação, fluxo principal de compra/publicação/partida, navegação entre temas e paridade Web/Mobile.
5. **Testes Não-Funcionais:** Performance/stress local, segurança básica (401/403/IDOR/payloads extras), acessibilidade por teclado e estabilidade de memória/FPS em jogos.

---

## 🔬 2. Técnicas Formais de Design de Testes

Não teste apenas o "caminho feliz". Aplique sistematicamente:

1. **Análise de Valor Limite (*Boundary Value Analysis*):**
   - Teste `0`, `-1`, `1`, `max`, `max + 1`, strings vazias `""`, apenas espaços `"   "`, Unicode/emojis/acentuação PT-BR, valores monetários com centavos (`0.01`, `999999.99`).
2. **Particionamento de Equivalência & Testes Negativos:**
   - Payload com campos extras inesperados (`422` por `extra="forbid"`).
   - Usuário não autenticado (`401`), usuário autenticado acessando recurso de terceiro ou outro tenant (`403`/`404`).
   - Arquivo corrompido ou extensão falsificada (ex: `.html` renomeado para `.jpg`).
3. **Concorrência, Idempotência & Resiliência:**
   - Duplo clique / requisições simultâneas no mesmo endpoint de mutação (curtir, pagar, sacar, votar) → sem duplicidade nem saldo negativo.
   - Queda de rede / timeout / reconexão (especialmente em Mobile e Multiplayer Realtime).
4. **Zero Tolerância a Testes Flaky:**
   - Testes devem ser 100% determinísticos e isolados (banco em memória/SQLite temporário, fixtures próprias, mocks de relógio/rede, **nunca** `sleep(2)` arbitrário para aguardar assincronismo).

---

## 🎮 3. Matriz Específica por Tipo de Produto

| Tipo de Projeto | O Que Validar Obrigatoriamente |
|---|---|
| **Sistemas Web / APIs** | Spec Match, regressão dos fluxos críticos, 401/403/422, Zero Data Loss, build limpo, stress local p95. |
| **Sites Estáticos / SEO** | Zero links quebrados, mobile (`360px`) + desktop (`1280px`), canonical, OpenGraph, JSON-LD, imagens otimizadas. |
| **Apps Mobile (RN/Expo)** | `tsc --noEmit`, iOS + Android, safe areas/notch, modo offline, teclado cobrindo inputs, paridade com Web. |
| **Jogos Multiplataforma** | 60 FPS estáveis, comportamento idêntico em 60Hz/120Hz, troca de fase sem vazamento de VRAM (`renderer.info.memory`), pausa ao perder foco, teclado + mouse + gamepad, e em multiplayer: desconexão/reconexão e validação anti-cheat no servidor. |

---

## 📋 4. Fluxo de Portão de Bloqueio & Relato de Bugs

```mermaid
flowchart TD
    Req[Especificação / Demanda] --> Func[1. Spec Match & Testes Funcionais]
    Func --> Regress[2. Suíte Automatizada & Regressão]
    Regress --> Edge[3. Bordas, Segurança, A11y & Lint]
    Edge --> Perf[4. Build Limpo & Stress / FPS Local]

    Perf --> Pass{100% Aprovado?}
    Pass -->|Sim| Signoff[✅ Sign-off QA Aprovado]
    Pass -->|Não / Quebrou| BugReport[🚨 Reportar Bug & Bloquear Entrega]
    BugReport --> DevFix[Correção]
    DevFix --> Func
```

Quando detectar qualquer falha ou divergência da spec, bloqueie a entrega e reporte:

```markdown
### 🚨 [QA BUG REPORT] — <Título Curto e Preciso>
- **Severidade:** [Bloqueador | Alta | Média | Baixa]
- **Módulo Afetado:** [Frontend Web | Mobile | Backend API | Banco de Dados | Game Client/Server | Infra]
- **Especificação / Invariante Violada:** <Trecho da spec ou regra violada>

#### 🔁 Passos para Reproduzir:
1. Executar a ação X no ambiente local.
2. Fornecer os parâmetros Y.
3. Observar o resultado Z.

#### ❌ Comportamento Incorreto Obtido:
<Erro exato, status code, stack trace ou evidência visual>

#### ✅ Comportamento Esperado:
<Comportamento definido pela especificação>

#### 🛠️ Ação Requerida:
Corrigir antes de revalidar e liberar a entrega.
```

---

## ⚡ 5. Critérios Mandatórios para Sign-off do QA

- [ ] 100% dos critérios da especificação atendidos (Spec Match).
- [ ] Zero bugs Bloqueadores ou de Alta severidade em aberto.
- [ ] Todos os testes unitários, integração, regressão e linters 100% verdes (zero testes pulados/flaky).
- [ ] Casos de borda, permissões (401/403) e preservação de dados (Zero Data Loss) validados.
- [ ] Builds e typechecks de todas as camadas afetadas concluídos com código `0`.
- [ ] Invariantes específicas do projeto (`.agents/ENTRYPOINT.md`) integralmente cumpridas.
- [ ] Alterações validadas commitadas (`git commit` em Conventional Commits, zero `.env`/segredos) e enviadas com `git push` para o repositório remoto do projeto.
