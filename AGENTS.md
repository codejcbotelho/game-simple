# Diretrizes de IA & Skills — game-simple

<!-- BEGIN CENTRAL-SKILLS-INSTRUCTION -->
> **🔄 SKILLS CENTRALIZADAS & GIT COMMIT/PUSH (MANDATÓRIO — macOS & Windows / Multi-Diretório):**
> As skills compartilhadas de IA deste projeto vêm do repositório central `skills` (localizado via `$SKILLS_REPO_PATH`, `~/.skills-sync.json` ou fallback relativo `../skills`; manifesto `.agents/skills-manifest.json`).
> - **No início de toda sessão:** resgate as skills mais atualizadas (`"${SKILLS_REPO_PATH:-../skills}/bin/skills-sync" pull --project . --git-pull` no macOS/Linux, ou `python "$env:SKILLS_REPO_PATH\bin\skills-sync.py" pull --project . --git-pull` no Windows).
> - **Ao evoluir qualquer skill compartilhada:** promova de volta ao central e propague aos demais projetos com `sync --all --remote` (ou `sync --all --commit`).
> - **Commit & Push obrigatórios ao concluir alterações:** após validar lint, build e testes locais (sem commitar `.env`/segredos), sempre faça `git commit` (Conventional Commits) das alterações feitas e `git push` para o repositório remoto do projeto.
> - Regra completa: `.agents/rules/central-skills-sync.md`.
<!-- END CENTRAL-SKILLS-INSTRUCTION -->

## 🛠️ Skills e Governança
- **Manifesto de skills:** `.agents/skills-manifest.json`
- **Herança central (Antigravity):** `.agents/skills.json` -> `../skills/skills.json`
- **Regra obrigatória de sync:** `.agents/rules/central-skills-sync.md`
- **Skills sincronizadas:** `.agents/skills/*/SKILL.md`
