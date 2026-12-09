---
name: skills-sync
description: >-
  Use whenever creating, updating, evolving, or pulling shared AI skills across projects.
  Governs synchronization between project .agents/skills/ directories and the central
  skills repository (../skills), enforcing project-agnostic shared skills vs local-only skills.
---

# 🔄 Skill: Central Skills Governance & Bidirectional Sync

> **Propósito:** Garantir que toda evolução em skills compartilhadas de IA feita em qualquer projeto seja promovida para o repositório central (`../skills`) e propagada de volta para os demais projetos inscritos, mantendo um único ponto de verdade (*Single Source of Truth*) sem misturar dados específicos de um projeto em skills compartilhadas.

---

## 🏛️ 1. Separação de Responsabilidades (Shared vs. Local)

| Tipo | Onde Vive | O Que Conter | Exemplos |
|---|---|---|---|
| **Skill Compartilhada** | Central `../skills/skills/<nome>/SKILL.md` (sincronizada em `.agents/skills/<nome>/`) | Princípios de engenharia, padrões de código, arquitetura reutilizável, segurança, checklists agnósticos de projeto | `aws-solutions-architect`, `backend-python-serverless`, `database-dba`, `qa-engineer` |
| **Skill Local do Projeto** | Apenas em `.agents/skills/<nome>/` (listada em `local_only` no `.agents/skills-manifest.json`) | Fluxos, scripts e lore exclusivos daquele repositório | `session-init-checklist`, `test-runner`, `editorial-ai-specialist`, `toro-dedo-architecture` |
| **Regras & Specs do Projeto** | `.agents/ENTRYPOINT.md`, `.agents/rules/`, `.agents/specs/` | IDs de CloudFront, nomes de buckets S3, nomes de tabelas, paletas da marca, credenciais de teste local | `core-architecture.md`, `data-models.md`, `ui-and-tokens.md` |

> **Regra de Ouro:** JAMAIS grave IDs de CloudFront, nomes de buckets, senhas de teste, nomes de tabelas proprietárias ou domínios específicos dentro de uma skill compartilhada. Mantenha a skill compartilhada genérica e referencie `.agents/rules/` e `.agents/specs/` do projeto atual.

---

## ⚡ 2. Comandos de Sincronização (`skills-sync` — macOS, Windows e Linux)

O CLI funciona nativamente em **macOS/Linux** (`bin/skills-sync`) e **Windows** (`python bin\skills-sync.py`, `bin\skills-sync.cmd` ou `bin\skills-sync.ps1`).
Como os mesmos projetos podem existir em pastas ou drives diferentes entre máquinas (ex.: `~/Projects` no Mac vs. `D:\Dev` ou `C:\Projetos` no Windows), localize o repositório central na ordem:
1. Variável de ambiente **`SKILLS_REPO_PATH`**
2. Arquivo local da máquina **`~/.skills-sync.json`** (`%USERPROFILE%\.skills-sync.json` no Windows), criado por `setup-machine`
3. Caminho relativo padrão (`../skills`)

```bash
# macOS / Linux (ou substitua por: python "$env:SKILLS_REPO_PATH\bin\skills-sync.py" no Windows)

# 1. Ver estado de sincronização do projeto atual (ou de todos desta máquina)
../skills/bin/skills-sync status --project .
../skills/bin/skills-sync status --all

# 2. Resgatar atualizações mais recentes do repositório central (e do GitHub com --git-pull)
../skills/bin/skills-sync pull --project . --git-pull

# 3. Promover evoluções feitas localmente em uma skill compartilhada para o central
../skills/bin/skills-sync push --project . --commit

# 4. Sincronização bidirecional completa (Mac <-> GitHub <-> Windows)
#    --remote equivale a: --git-pull --commit --git-push
../skills/bin/skills-sync sync --all --remote
#    (ou apenas local, sem remote):
../skills/bin/skills-sync sync --all --commit

# 5. Ver diff detalhado antes de sincronizar
../skills/bin/skills-sync diff --project . [nome-da-skill]

# 6. Promover uma nova skill criada no projeto para o catálogo central
../skills/bin/skills-sync promote <nome-da-skill> --project . --commit

# 7. Inscrever ou remover uma skill central neste projeto
../skills/bin/skills-sync add <nome-da-skill> --project .
../skills/bin/skills-sync remove <nome-da-skill> --project .

# 8. Validar saúde, frontmatter e vazamento de dados específicos de projeto
../skills/bin/skills-sync doctor --all
```

---

## 💻🪟 2.5. Uso Multi-Máquina (macOS ↔ Windows em Diretórios Diferentes)

- **Hashes imunes a CRLF/LF:** o cálculo SHA-256 normaliza `\r\n` -> `\n` em arquivos de texto e o `.gitattributes` impõe LF em `.md`/`.py`/`.json`/`.sh` e CRLF em `.cmd`/`.ps1` — o Windows nunca gera falso `CONFLICT` contra o Mac.
- **Registro local por máquina (`projects.local.json`):** fica no `.gitignore` do repositório central `skills`. Quando projetos estão em pastas/drives diferentes no Windows, o registro deles vai para `projects.local.json` sem sujar `projects.json` no Git.
- **Setup automático em uma máquina nova (ex.: ao clonar `skills` no Windows):**
  ```powershell
  # Escaneia uma ou mais pastas/drives, descobre todos os projetos com .agents/skills-manifest.json,
  # grava %USERPROFILE%\.skills-sync.json, atualiza projects.local.json, puxa skills e instala hooks cross-OS:
  python .\bin\skills-sync.py setup-machine --scan C:\Projetos D:\Games
  ```
- **Descobrir novos projetos clonados depois:**
  ```powershell
  python .\bin\skills-sync.py discover C:\Projetos D:\Games
  ```
- **Trocar de máquina (MacBook → Windows ou vice-versa):** rode `sync --all --remote` ao encerrar ou iniciar o dia para manter o repositório central no GitHub e todos os projetos locais em dia.

---

## 🔁 3. Fluxo Obrigatório ao Evoluir uma Skill Compartilhada

Sempre que, durante uma tarefa em qualquer projeto, você aprimorar uma skill listada em `skills` no `.agents/skills-manifest.json`:

1. **Generalize a melhoria:** Certifique-se de que a evolução agrega valor reutilizável (sem hardcode de IDs/buckets/domínios do projeto).
2. **Valide o diff e rode o doctor:**
   ```bash
   ../skills/bin/skills-sync diff --project .
   ../skills/bin/skills-sync doctor --project .
   ```
3. **Promova para o central e propague (com Commit & Push):**
   ```bash
   ../skills/bin/skills-sync sync --all --remote
   # Opcional: commitar e fazer push apenas dos arquivos gerenciados de skills/instruções nos projetos:
   ../skills/bin/skills-sync commit-projects --all
   ```
   *(Obs.: o Git Hook `post-commit` nos projetos também promove e faz `git push` automático no central ao commitar mudanças em `.agents/skills/`, sem nunca sobrescrever conflitos silenciosamente.)*
4. **Commit & Push Obrigatórios no Repositório do Projeto:**
   - Ao concluir qualquer alteração válida em um projeto (após lint, build e testes locais verdes, sem incluir `.env` ou segredos), **sempre** faça `git commit` (Conventional Commits) das alterações realizadas e `git push` para o repositório remoto do projeto (`origin`), garantindo que todas as máquinas (macOS e Windows) tenham sempre o código e as skills sincronizados.
5. **Resolução de Conflitos:** Se uma skill foi editada tanto no projeto quanto no repositório central desde o último sync, o `skills-sync` reportará estado `CONFLICT` e exibirá o diff. Faça o merge manual preservando ambas as evoluções e confirme com `skills-sync push --project . --force --commit --git-push` (ou `--prefer-central` / `--prefer-local` quando intencional).

---

## 🆕 4. Integrando ou Criando um Novo Projeto com o Repositório Central

Para **criar/estruturar um repositório novo do zero** (com `.agents/ENTRYPOINT.md`, `specs/core-architecture.md`, `rules/`, skills locais `session-init-checklist` e `test-runner`, presets por stack ou detecção `--auto`), siga a skill [`new-project-bootstrap`](../new-project-bootstrap/SKILL.md) ou execute:

```bash
../skills/bin/skills-sync bootstrap /caminho/do/novo-projeto --preset fullstack-angular-python --git-init
# ou com detecção automática de stack:
../skills/bin/skills-sync bootstrap /caminho/do/novo-projeto --auto --git-init
```

Para **apenas conectar um projeto já estruturado** ao central:

```bash
../skills/bin/skills-sync init /caminho/do/projeto --skills aws-solutions-architect,qa-engineer,skills-sync --install-hooks
```

O comando `init` configura automaticamente as 4 camadas de sincronização no projeto:
1. **`.agents/skills-manifest.json`** — lista de skills assinadas, `local_only` e hashes SHA-256.
2. **`.agents/skills.json`** — herança nativa Antigravity apontando para `../skills/skills.json`.
3. **`.agents/rules/central-skills-sync.md`** (`trigger: always_on`) + bloco obrigatório em **`AGENTS.md`**, **`GEMINI.md`**, **`CLAUDE.md`** (e `.cursorrules` se existir) instruindo todo agente a sempre buscar/sincronizar do central.
4. **Git Hooks** (`post-commit`, `post-merge`, `post-checkout`) para sync automático.

Para atualizar as instruções padronizadas em todos os projetos já inscritos a qualquer momento:
```bash
../skills/bin/skills-sync ensure-instructions --all
```
