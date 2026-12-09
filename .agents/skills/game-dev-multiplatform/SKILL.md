---
name: game-dev-multiplatform
description: >-
  Use when designing, building, optimizing, or packaging single-player or multiplayer
  2D/3D games across Web, Desktop (Electron macOS arm64/x64, Windows, Linux), or Mobile
  (Three.js, WebGL, Canvas2D, Pygame, Socket.IO authoritative server, fixed-timestep loop,
  unified input keyboard/mouse/gamepad/touch, Web Audio, GPU disposal, and cross-platform builds).
---

# 🎮 Skill: Multiplatform Game Engineering (2D/3D, Single & Multiplayer)

> **Propósito:** Construir jogos fluidos (60/120 FPS), estáveis, responsivos e empacotáveis para múltiplas plataformas (**Web**, **Windows**, **macOS Intel & Apple Silicon**, **Linux** e **Mobile**) usando padrões profissionais de engenharia de jogos: simulação determinística de timestep fixo, gestão rigorosa de memória GPU, abstração de input multiplataforma, áudio espacial resiliente, servidor autoritativo para multiplayer e pipeline de build cross-platform.
> **Contexto do Projeto:** Consulte `.agents/specs/` e skills locais do jogo (ex: lore, mapas, empacotamento específico) para regras de gameplay, coordenadas e scripts de release próprios.
> **Referências Práticas:**
> - [references/game-architecture-patterns.md](./references/game-architecture-patterns.md) — Fixed-Timestep Loop, Input Mapper (Teclado/Gamepad/Touch), GPU Disposal Helper e Servidor Autoritativo Socket.IO.
> - [references/free-assets-and-audio-sources.md](./references/free-assets-and-audio-sources.md) — Bases curadas de **assets 3D, PBR, SFX, trilhas sonoras, fontes e ícones com licenças livres** (CC0 / CC BY / Royalty-Free), proteção contra Content ID e pipeline de importação/créditos (`ASSETS_CREDITS.md`).

---

## ⏱️ 1. Game Loop Determinístico & Ciclo de Vida

1. **Fixed-Timestep Accumulator (Simulação Independente de FPS):**
   - **Nunca** multiplique física/gravidade/colisão diretamente por um `dt` variável sem limite — monitores 60Hz, 120Hz, 144Hz ou quedas de aba quebram pulos, colisão (*tunneling*) e velocidades.
   - Simule física e lógica em passo fixo (`FIXED_DT = 1 / 60`), faça clamp do `frameDelta` (`Math.min(delta, 0.1)` para evitar *spiral of death* ao voltar de outra aba) e use o resto (`alpha = accumulator / FIXED_DT`) para interpolar a renderização.
2. **Máquina de Estados Explícita (Game State Machine):**
   - Separe claramente os estados globais: `BOOT -> LOADING -> MENU -> PLAYING -> PAUSED -> ROUND_END / GAME_OVER`.
   - Escute `visibilitychange` e `blur` da janela para pausar automaticamente jogos single-player e suspender/baixar volume do áudio.
   - Todo recurso criado na entrada de uma cena/fase (listeners, timers, `AudioNode`, objetos 3D) DEVE ser limpo simetricamente no `exit()`/`dispose()`.

---

## 🚀 2. Performance 3D / 2D & Higiene de Memória GPU (Three.js / WebGL / Canvas)

1. **Orçamento de Draw Calls & Instancing:**
   - Mantenha draw calls sob controle (`< 100` em Web/mobile, `< 250` em desktop).
   - Use **`THREE.InstancedMesh`** para objetos repetidos (pilares, árvores, lâmpadas, props, projéteis) e **Object Pooling** para entidades efêmeras (partículas, tiros, inimigos) — **evite `new THREE.Vector3()` ou alocações por frame dentro do loop `update()`** para impedir pausas de Garbage Collector (*GC stutter*).
2. **Zero Vazamento de VRAM (`dispose()` Obrigatório):**
   - Ao trocar de fase/mapa ou remover entidades, libere explicitamente `geometry.dispose()`, `material.dispose()` e `texture.dispose()`. Monitore `renderer.info.memory` (`geometries`, `textures`) durante testes de troca de fase!
3. **Resolução, Sombras & Qualidade Adaptativa:**
   - Limite o `pixelRatio` do renderer: `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))` (evita renderizar 4K/5K desnecessário em telas Retina/HiDPI).
   - Prefira sombras estáticas/baked ou mapas de sombra econômicos (`1024`–`2048`) com frustum justo ao redor do jogador.
   - Ofereça presets de qualidade (`Alto` / `Médio` / `Baixo`) ajustando sombras, antialias, distância de neblina/render e partículas.
4. **Colisão Eficiente (Broadphase + Narrowphase):**
   - Evite testar colisão $O(N^2)$ contra todas as paredes/entidades a cada frame; use **Spatial Hash Grid**, **AABB pré-calculadas** ou **BVH** para filtrar candidatos antes do teste fino/raycast.

---

## 🕹️ 3. Abstração de Input Multiplataforma & Game Feel

1. **Camada Unificada de Ações (Input Action Map):**
   - O código de gameplay nunca consulta diretamente `"KeyW"` ou `gamepad.buttons[0]` espalhados — ele consulta intenções normalizadas (`moveX`, `moveY`, `jumpPressed`, `interactHeld`, `aimActive`).
   - Suporte nativo a:
     - **Teclado + Mouse** (Pointer Lock com tratamento gracioso de `pointerlockerror` e saída via `Escape`).
     - **Gamepad API** (deadzone radial `>= 0.15` nos analógicos para evitar drift, detecção de `gamepadconnected`/`gamepaddisconnected`, suporte a vibração/rumble quando disponível).
     - **Touch / Mobile** (joystick virtual + botões de ação respeitando `safe-area-inset` e `touch-action: none`).
2. **Game Feel ("Juice") & Conforto:**
   - Aplique **coyote time** (80–120ms) e **input buffering** (100ms) em jogos de plataforma/ação para controles responsivos.
   - Forneça controle de sensibilidade de câmera, inversão de eixo Y, opção de reduzir *camera shake* / *head-bob* (evita *motion sickness* / acessibilidade) e HUD legível em 16:9, ultrawide e telas menores.

---

## 🔊 4. Engenharia de Áudio, Assets Livres & Licenciamento

- **Desbloqueio de Autoplay:** Inicialize ou chame `audioContext.resume()` no primeiro gesto do usuário (`pointerdown`/`keydown`).
- **Mixer em Buses:** Separe nós de ganho `Master -> [Music, SFX, Ambient/UI]` com volume persistido nas configurações do jogador.
- **Áudio Espacial 3D & Pooling:** Use `PannerNode` (`HRTF` ou `equalpower`) com faixas **mono** para fontes posicionais no mundo 3D; limite vozes simultâneas do mesmo efeito sonoro (cooldown mínimo 30–60ms) para evitar clipping/distorção.
- **Curadoria de Assets 3D, SFX & Trilhas com Licenças Livres:**
  - Consulte a lista completa e filtrada por licença em [references/free-assets-and-audio-sources.md](./references/free-assets-and-audio-sources.md) (**3D/PBR:** Kenney, Quaternius, KayKit, Poly Haven, AmbientCG, Poly Pizza, Mixamo; **SFX:** Freesound `CC0`/`CC BY`, Sonniss GDC, Kenney Audio, jsfxr/ChipTone; **Trilhas:** FreePD `CC0`, Incompetech `CC BY 4.0`, Peritune, OpenGameArt, Musopen; **HUD/Controles:** Kenney Input Prompts, Game-icons.net).
  - **Regra Jurídica:** Priorize **CC0** e **CC BY 4.0** (evite `CC BY-NC` e `CC BY-ND` em jogos comerciais e evite faixas com Content ID). Registre obrigatoriamente autor, link e licença de cada asset externo em `ASSETS_CREDITS.md` (e na tela de Créditos do jogo).

---

## 🌐 5. Arquitetura Multiplayer Realtime (Socket.IO / WebSockets)

Para jogos online multiplayer (ex: salas, física compartilhada, partidas competitivas):

1. **Servidor Autoritativo (Regra Inviolável Anti-Cheat):**
   - O **servidor** detém o estado real do jogo (posições, colisões, projéteis, dano, eliminações, pontuação, timers de rodada).
   - O cliente envia **intenções/inputs** (`{ seq, moveX, moveZ, aimYaw, action }`) e **nunca** dita `"matei jogador X"` ou `"minha posição é Y"` sem validação física no servidor (velocidade máxima, cooldown, alcance).
2. **Contrato Compartilhado (`shared/`):**
   - Centralize tipos TypeScript, constantes físicas, dimensões de mapa, nomes de eventos e limites de sala em `shared/` consumido por `client/` e `server/` (zero divergência de protocolo).
3. **Tick Rate, Predição & Interpolação:**
   - Simulação do servidor em tick fixo (`20–60Hz`); broadcast de snapshots compactos (`20–30Hz`, números arredondados/delta-compressed).
   - No cliente: **Client-Side Prediction + Server Reconciliation** para o jogador local e **Entity Interpolation** (buffer de ~80–120ms) para jogadores remotos, garantindo movimento suave mesmo com jitter de rede.
4. **Resiliência de Sala & Segurança:**
   - Valide todos os payloads de socket (tipos, NaN/Infinity, tamanho de nickname, rate limit de eventos por segundo).
   - Trate desconexão limpa, remoção de jogadores fantasmas, migração/fechamento de salas vazias e reconexão sem vazar timers/intervalos.

---

## 📦 6. Empacotamento & Distribuição Multiplataforma (Web, macOS, Windows, Linux)

1. **Caminhos Portáveis (Vite + Electron + Web):**
   - Configure `base: './'` no `vite.config` para que o mesmo build funcione tanto em servidor HTTP quanto carregado via `file://` dentro do Electron.
   - Carregue assets relativos (`./assets/...`), nunca caminhos absolutos de disco.
2. **Electron Seguro & Enxuto:**
   - `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true` (quando viável) e comunicação explícita via `preload` (`contextBridge`).
   - Remova menus padrão de dev em produção, habilite fullscreen/alt-enter limpo e trate atalhos do SO (`Cmd+Q` no macOS, `Alt+F4` no Windows).
3. **Alvos de Build & Permissões Cross-Platform:**
   - **Web:** Build estático otimizado (assets comprimidos WebP/GLB Draco/OGG-MP3, cache longo em S3+CloudFront).
   - **Windows (`x64`):** Portátil `.exe` e/ou instalador NSIS com ícone `.ico`.
   - **macOS (`arm64` Apple Silicon + `x64` Intel):** `.app`/`.dmg`/`.zip` preservando permissões executáveis Unix (`0755`) e symlinks dos frameworks internos.
   - **Save Data Portável:** Salve progresso e configurações em diretório de usuário do SO (`app.getPath('userData')` no Electron, `localStorage` com versionamento de schema na Web) — nunca escreva saves dentro da pasta de instalação do executável (quebra em macOS `.app` read-only e Windows `Program Files`).

---

## 📋 7. Checklist Profissional de Game Dev Multiplataforma

- [ ] Simulação roda em **fixed-timestep** com clamp de `dt` (comportamento idêntico em 60Hz e 144Hz)?
- [ ] Zero alocações por frame desnecessárias no loop principal e `dispose()` completo de geometrias/materiais/texturas ao trocar de cena?
- [ ] `pixelRatio` limitado (`<= 2`) e draw calls otimizados (`InstancedMesh`/pooling)?
- [ ] Inputs abstraídos por ações (Teclado+Mouse, Gamepad com deadzone e/ou Touch) e opção de conforto visual?
- [ ] Áudio desbloqueia no primeiro gesto, possui buses Master/Music/SFX e respeita `visibilitychange`?
- [ ] Em multiplayer: servidor é autoritativo, valida NaN/rate-limit/física, usa tipos `shared/` e interpola jogadores remotos?
- [ ] Builds Web + Desktop (`base: './'`, Electron com `contextIsolation: true`, saves fora da pasta de instalação) validados sem erros?
