# 🎵🎨 Guia de Fontes Gratuitas & Licenças Livres para Jogos (3D, 2D, SFX, Trilhas & UI)

> Complemento oficial de [`SKILL.md`](../SKILL.md) para busca, curadoria, governança de licenças e otimização técnica de assets gratuitos em jogos comerciais e indie (Web, Desktop, Mobile e Godot/Three.js).

---

## ⚖️ 1. Guia Rápido de Licenças para Jogos Comerciais (Evite DMCA / Takedowns)

Antes de baixar qualquer asset para o repositório, verifique **sempre** a licença na página oficial da obra:

| Licença | Uso Comercial | Exige Crédito | Pode Editar/Mixar | Recomendação |
|---|:---:|:---:|:---:|---|
| **CC0 (Domínio Público)** | ✅ Sim | ❌ Não (opcional) | ✅ Sim | 🥇 **Padrão Ouro** — zero burocracia jurídica. |
| **CC BY 4.0 / 3.0 / OGA-BY** | ✅ Sim | ✅ **Obrigatório** | ✅ Sim | 🥈 Excelente — registre em `ASSETS_CREDITS.md` e na tela de Créditos do jogo. |
| **SIL OFL (Fontes)** | ✅ Sim | ❌ Não (embutida) | ✅ Sim | 🥇 Padrão de mercado para fontes tipográficas em jogos. |
| **Royalty-Free Permissiva** (Sonniss GDC, Pixabay, Mixkit, Mixamo) | ✅ Sim | Geralmente não | ✅ Sim | ✅ Muito boa — apenas **nunca redistribua o asset cru isolado** fora do jogo. |
| **CC BY-NC** (*Non-Commercial*) | ❌ **NÃO** | ✅ Sim | ✅ Sim | 🚫 **Evite** se o jogo for vendido, tiver anúncios, patrocínio ou monetização. |
| **CC BY-ND** (*NoDerivatives*) | ✅ Sim | ✅ Sim | ❌ **NÃO** | 🚫 **Evite** — impede cortar loops, remixar áudio ou adaptar malhas 3D. |
| **CC BY-SA / GPL** (*Copyleft*) | ✅ Sim | ✅ Sim | ✅ Sim | ⚠️ Cuidado — exige compartilhar derivados sob a mesma licença. |

> **⚠️ Aviso Crítico de Content ID (YouTube / Twitch / Streamers):** Mesmo trilhas gratuitas/royalty-free podem estar cadastradas em sistemas de Content ID, desmonetizando vídeos de quem joga seu game! Prefira faixas **CC0 / CC BY explicitamente livres de Content ID** (FreePD, OpenGameArt CC0, Incompetech, Peritune) e evite usar faixas suspeitas sem checar a política do autor.

---

## 🧊 2. Assets 3D, Personagens, Animações & Texturas PBR

| Fonte | URL | Licença Predominante | Melhor Para |
|---|---|---|---|
| **Kenney** | `https://kenney.nl/assets` | **CC0** | Kits low-poly 3D (`.glb`/`.fbx`), 2D, UI e ícones com estilo visual super consistente e ultra leve. |
| **Quaternius** | `https://quaternius.com` | **CC0** | Pacotes 3D low-poly estilizados (personagens com rigging/animações, monstros, natureza, sci-fi, urbano) em `.glb`/`.fbx`. |
| **KayKit (Kay Lousberg)** | `https://kaylousberg.itch.io` | **CC0** | Kits modulares 3D estilizados (personagens, dungeons, prototipagem, props) muito limpos. |
| **Poly Haven** | `https://polyhaven.com` | **CC0** | Texturas PBR fotorrealistas (1K–8K), HDRIs para iluminação/skybox e modelos 3D realistas AAA. |
| **AmbientCG** | `https://ambientcg.com` | **CC0** | Biblioteca massiva de materiais PBR (Albedo, Normal, Roughness, AO, Displacement) e HDRIs. |
| **Poly Pizza** | `https://poly.pizza` | **CC0 / CC BY** *(filtrar)* | Milhares de modelos 3D low-poly prontos em `.glb` com preview instantâneo. |
| **Sketchfab** | `https://sketchfab.com` | Variada *(filtrar **Downloadable + CC0 ou CC BY**)* | Enorme variedade 3D — **nunca** baixe modelos `NC` ou `ND` para jogos comerciais. |
| **Mixamo (Adobe)** | `https://www.mixamo.com` | **Royalty-Free comercial** | Auto-rigging + biblioteca extensa de animações 3D humanoides (`.fbx`, importável direto no Godot 4 ou convertível para `.glb` via Blender). |
| **OpenGameArt** | `https://opengameart.org` | **CC0 / CC BY / OGA-BY** *(filtrar)* | Sprites 2D, tilesets, modelos 3D e texturas da comunidade indie. |
| **itch.io Free Assets** | `https://itch.io/game-assets/free` | Variada *(ler licença na página)* | Milhares de pacotes 2D/3D/pixel art/shaders/UI criados por artistas indie. |
| **BlenderKit (Free)** | `https://www.blenderkit.com` | **CC0 / Royalty-Free** | Modelos e materiais direto dentro do Blender para otimizar e exportar em `.glb`. |

---

## 🔊 3. Efeitos Sonoros (SFX) & Foley Gratuitos

| Fonte | URL | Licença Predominante | Melhor Para |
|---|---|---|---|
| **Freesound** | `https://freesound.org` | **CC0 / CC BY** *(usar filtro de licença!)* | Maior acervo colaborativo de SFX/foley/ambientes do mundo (passos, portas, terror, natureza, impactos). **Sempre filtre por `CC0` ou `CC BY`.** |
| **Sonniss GDC Audio Bundles** | `https://sonniss.com/gameaudiogdc` | **Royalty-Free comercial** *(sem crédito obrigatório)* | Dezenas de GB de SFX profissionais de estúdio (nível AAA) liberados gratuitamente nos pacotes anuais da GDC. |
| **Kenney Audio** | `https://kenney.nl/assets/category:Audio` | **CC0** | Cliques de UI, RPG, impactos, passos, sci-fi e jingles super leves. |
| **Pixabay Sound Effects** | `https://pixabay.com/sound-effects/` | **Pixabay Content License** *(comercial livre)* | SFX rápidos para UI, ambiente, impacto e suspense. |
| **Mixkit Sound Effects** | `https://mixkit.co/free-sound-effects/` | **Mixkit Free License** *(comercial)* | Efeitos limpos e bem mixados para menus, ações e transições. |
| **OpenGameArt SFX** | `https://opengameart.org` *(tipo Sound Effect)* | **CC0 / CC BY** | Sons retrô, arcade, monstros, armas e interface. |
| **jsfxr / sfxr** | `https://sfxr.me` | **100% seu (gerado na hora)** | Síntese instantânea de SFX arcade/UI/retro em `.wav`. |
| **ChipTone** | `https://sfbgames.itch.io/chiptone` | **100% seu (sintetizador)** | Geração rápida de efeitos sonoros estilizados sem depender de bibliotecas externas. |

> **⚠️ Atenção — BBC Sound Effects (`sound-effects.bbcrewind.co.uk`):** Embora gratuito para download, a licença *RemArc* da BBC permite **apenas uso pessoal/educacional/pesquisa** — **NÃO** use gratuitamente em jogos comerciais.

---

## 🎵 4. Trilhas Sonoras & Músicas com Licenças Livres

| Fonte | URL | Licença | Melhor Para |
|---|---|---|---|
| **FreePD** | `https://freepd.com` | **CC0 (Domínio Público)** | Músicas 100% livres (sem crédito obrigatório e livres de Content ID) organizadas por clima (*Horror, Upbeat, Epic, Comedy, Electronic*). |
| **Incompetech (Kevin MacLeod)** | `https://incompetech.com/music/royalty-free/music.html` | **CC BY 4.0** | Acervo gigante e confiável por gênero/mood (terror psicológico, suspense, ação, comédia, orquestral); exige crédito padrão. |
| **Peritune** | `https://peritune.com` | **CC BY 4.0** | Trilhas profissionais de RPG, horror, fantasia, batalha e suspense — muitas com versões já cortadas em **loop perfeito**. |
| **OpenGameArt Music** | `https://opengameart.org` *(tipo Music)* | **CC0 / CC BY** | Trilhas feitas especificamente para loops de jogos (menu, gameplay, boss, horror). |
| **Musopen** | `https://musopen.org` | **CC0 / Domínio Público** | Gravações livres de música clássica, piano e cordas — excelente para jogos de terror gótico, drama e mistério. |
| **Pixabay Music** | `https://pixabay.com/music/` | **Pixabay Content License** | Trilhas modernas (dark ambient, synthwave, lo-fi, cinematográfico) — verifique aviso de Content ID em cada faixa. |

---

## 🔤 5. Fontes Tipográficas & Ícones Multiplataforma (HUD / Controles)

- **Kenney Input Prompts** (`https://kenney.nl/assets/input-prompts`) — **CC0** — Ícones prontos de teclas e botões para **Teclado, Mouse, Xbox, PlayStation, Nintendo Switch e Steam Deck** (indispensável em jogos multiplataforma!).
- **Game-icons.net** (`https://game-icons.net`) — **CC BY 3.0** — Mais de 4.000 ícones SVG para HUD, inventário, status e conquistas.
- **Google Fonts** (`https://fonts.google.com`) & **Fontshare** (`https://www.fontshare.com`) — **SIL OFL** — Fontes de alta qualidade com licença comercial livre para embutir em jogos.

---

## 🛠️ 6. Pipeline Técnico de Importação & Otimização (Antes de Commitar)

1. **Modelos 3D:**
   - Padronize em **`.glb` (glTF 2.0 binário)** com escala real (`1 unidade = 1 metro`), pivô limpo na base e malha otimizada (use compressão Draco/Meshopt na Web ou LODs no Godot 4).
   - Redimensione texturas antes de embutir: `512×512` ou `1024×1024` para props/low-poly, máximo `2048×2048` para cenários/heróis (WebP ou compressão VRAM ETC2/ASTC/BC7).
2. **Áudio:**
   - **Áudio Espacial 3D (`PannerNode` / `AudioStreamPlayer3D`):** Converta obrigatoriamente para **MONO** (fontes estéreo não espacializam corretamente no espaço 3D!).
   - **SFX curtos (`< 3s`):** `.wav` (16-bit, 44.1 kHz, mono) ou `.ogg` leve em memória.
   - **Trilhas / Ambientes longos:** **`.ogg` (Vorbis)** para loops sem salto (*gapless*) em Godot/Desktop (na Web/Safari inclua `.mp3`/`.m4a` ou decodificação Web Audio) com streaming habilitado.
   - Normalize volume (`-14 LUFS` em trilhas, mantendo headroom para SFX) e apare silêncio no início/fim de arquivos de loop.
3. **Registro Obrigatório de Créditos (`ASSETS_CREDITS.md`):**
   - Sempre que adicionar qualquer asset externo ao jogo, registre imediatamente em `ASSETS_CREDITS.md` na raiz do projeto:

```markdown
# Créditos & Licenças de Assets

| Asset / Arquivo | Categoria | Autor | Fonte (URL) | Licença | Alterações |
|---|---|---|---|---|---|
| `assets/audio/bgm_menu.ogg` | Música | Kevin MacLeod | https://incompetech.com/... | CC BY 4.0 | Cortado em loop e normalizado |
| `assets/models/pillar.glb` | 3D | Kenney | https://kenney.nl/assets/... | CC0 | Nenhuma |
```
