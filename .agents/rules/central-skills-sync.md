---
trigger: always_on
---

# 🔄 Sincronização Obrigatória com o Repositório Central de Skills (macOS / Windows / Linux)

Este projeto consome suas skills compartilhadas de IA a partir do repositório central de skills (manifesto `.agents/skills-manifest.json` e herança nativa `.agents/skills.json`).

## Localização do Repositório Central (Multi-Máquina & Diretórios Diferentes)

Como este projeto pode ser aberto tanto no **macOS** quanto no **Windows** (em pastas ou drives diferentes), localize o repositório central nesta ordem de prioridade:
1. Variável de ambiente **`SKILLS_REPO_PATH`** (macOS/Linux: `$SKILLS_REPO_PATH` | Windows PowerShell: `$env:SKILLS_REPO_PATH`).
2. Arquivo local da máquina **`~/.skills-sync.json`** (`%USERPROFILE%\.skills-sync.json` no Windows), gerado automaticamente por `skills-sync setup-machine`.
3. Caminho relativo padrão: `../skills`.

## Regras Mandatórias para Todo Agente de IA (Antigravity / Gemini / Claude / Cursor / Codex)

1. **Sempre Buscar Skills Atualizadas no Início da Sessão:**
   - **macOS / Linux:**
     ```bash
     "${SKILLS_REPO_PATH:-../skills}/bin/skills-sync" pull --project . --git-pull
     ```
   - **Windows (PowerShell 5.1+ / 7+):**
     ```powershell
     $s = if ($env:SKILLS_REPO_PATH) { $env:SKILLS_REPO_PATH } else { '../skills' }; python "$s\bin\skills-sync.py" pull --project . --git-pull
     ```
   - Se a tarefa exigir uma skill do catálogo central ainda não assinada neste projeto, inscreva-a com `add <nome-da-skill> --project .`.

2. **Sempre Promover Evoluções de Volta ao Repositório Central (e Git Remote):**
   - Toda melhoria, correção ou novo padrão aplicado em uma skill compartilhada (listada em `skills` no `.agents/skills-manifest.json`) DEVE ser enviado ao central e propagado:
     ```bash
     # macOS / Linux (com --remote faz git pull + commit + git push quando houver origin)
     "${SKILLS_REPO_PATH:-../skills}/bin/skills-sync" sync --all --remote

     # Windows (PowerShell 5.1+ / 7+)
     $s = if ($env:SKILLS_REPO_PATH) { $env:SKILLS_REPO_PATH } else { '../skills' }; python "$s\bin\skills-sync.py" sync --all --remote
     ```
   - Para promover uma nova skill reutilizável criada neste projeto para o catálogo central:
     `skills-sync promote <nome-da-skill> --project . --commit`

3. **Separação Estrita (Zero Vazamento):**
   - **Nunca** grave caminhos absolutos (`/Users/...`, `C:\Users\...`), IDs de CloudFront, buckets S3, senhas de teste, nomes de tabelas ou domínios específicos deste projeto dentro de uma skill compartilhada.
   - Regras e detalhes exclusivos deste projeto permanecem em `.agents/rules/`, `.agents/specs/` e skills em `local_only`.

4. **Commit & Push Obrigatórios ao Concluir Alterações no Projeto (macOS ↔ Windows):**
   - Ao finalizar qualquer implementação, correção ou atualização válida neste projeto (após lint, build e testes locais 100% verdes):
     1. Revise `git status --short` e `git diff --stat` para garantir que nenhum arquivo sensível (`.env`, segredos, chaves privadas ou artefatos temporários) seja incluído.
     2. Faça **`git add`** das alterações realizadas, **`git commit`** com mensagem clara no padrão Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`) e **`git push`** para o repositório remoto do projeto (`origin` na branch atual).
     3. Se alguma skill compartilhada foi evoluída, execute também `sync --all --remote` para commitar e fazer `git push` no repositório central `skills`.
     4. *(Se o projeto ainda não tiver um remote configurado ou não for Git, informe o usuário; nunca use `git push --force` em `main`/`master` nem dispare deploy de produção sem autorização expressa.)*
