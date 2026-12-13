# AI Editor Skills — Multi-Agent Animation & Video Production Pack

**Compatible with:** **Google Antigravity** · **OpenAI Codex** · **Claude Code** · **Cursor** · **Windsurf** · **GitHub Copilot** · Any `SKILL.md`-compatible agent

A complete multi-agent skill bundle for directing, animating, rendering, voicing, mastering, and packaging stylized 2D-in-3D Shorts (`9:16`), tactile Blender dioramas, and long-form `10–12 min` widescreen films (`16:9`) — engineered to scale smoothly from **low-VRAM (`<= 4 GB`) entry GPUs** up to **`16+ GB` workstations**.

---

## Visual Style Showcase (`doomv-studio`)

| 1. Megalophobia & Cosmic Disaster (`16:9`) | 2. Comic / Anime "What If" 3D + Cel (`16:9` / `9:16`) | 3. Tactile Clay-Vinyl Stop-Motion (`Blender EEVEE`) |
| :---: | :---: | :---: |
| ![Megalophobia skyline reveal](skills/doomv-studio/samples/01-megalophobia-cinema.jpg) | ![Comic anime 3D cel hybrid](skills/doomv-studio/samples/02-whatif-3d-cel-hybrid.jpg) | ![Clay-vinyl diorama lookdev](skills/doomv-studio/samples/03-clay-vinyl-diorama.jpg) |
| Blender `.glb` city + 2.5D Z-displaced relief hero + cloud occlusion | `#1c1422` bold-ink 2-bone IK rigs, aura VFX, 2-frame hit-stops | Rounded clay rigs rendered on twos (`15 -> 30 fps`) + tilt-shift DoF |

| 4. Kinetic Motion Graphics & Cards (`9:16` / `16:9`) | 5. First-Person POV, Portals & Reflections (`Stage`) | 6. 2.5D Illustrated Manga / Parallax Hybrid |
| :---: | :---: | :---: |
| ![Kinetic split-screen lore cards](skills/doomv-studio/samples/04-kinetic-motion-cards.jpg) | ![POV portal and wet reflection](skills/doomv-studio/samples/05-pov-portal-sequence.jpg) | ![2.5D illustrated characters over 3D skyline](skills/doomv-studio/samples/06-25d-illustrated-parallax.jpg) |
| HyperFrames + GSAP bold comic-panel typography & comparisons | Dual render-target portals, wet vs. pooled floor roughness, MSAA | Layered hand-inked plates over lightweight 3D skylines |

---

## Included Skills

| Skill | What It Powers |
| :--- | :--- |
| [**DOOMV Studio**](skills/doomv-studio/SKILL.md) | 6-style visual animation router (with screenshots), hardware-tier scaling guide (`<= 4 GB` through `16+ GB`), Blender `.glb` + Remotion/HyperFrames recipes, and 6 starter code/CLI/shot-list templates. |
| [**Shorts Production**](skills/shorts-production/SKILL.md) | Hook-to-payoff storyboarding, image keyframing, multi-act "What If" comic/anime structure, clay-vinyl diorama rules, and quoted-only lip-sync gates. |
| [**Broadcast Audio Mastering**](skills/broadcast-audio-mastering/SKILL.md) | Free local CPU `kokoro-onnx` & `edge-tts` neural voice synthesis, Spotify `pedalboard` vocal chain, `np.memmap` spatial sidechain mixing, and two-pass `-14.5 LUFS` FFmpeg mastering. |
| [**Video Finishing**](skills/video-finishing/SKILL.md) | FFprobe diagnostics, local transcription, precision caption sync, aspect-ratio checks, and decoded MP4/audio verification. |
| [**Channel Research**](skills/channel-research/SKILL.md) | Channel performance analysis, outlier hook audits, and actionable production direction. |
| [**YouTube Packaging**](skills/youtube-packaging/SKILL.md) | Scroll-stopping high-CTR thumbnails, channel banners, metadata sidecars, and audience replies. |

---

## Universal Quick Install (Every Agent)

### Google Antigravity
- **Install as a full plugin bundle (`plugin.json` included):**
  - macOS / Linux: clone or copy this repo folder into `~/.gemini/config/plugins/doomv-ai-editor-skills/`
  - Windows: copy this repo folder into `%USERPROFILE%\.gemini\config\plugins\doomv-ai-editor-skills\`
- **Or install standalone skills:** copy `skills/*` into `~/.gemini/config/skills/` (global) or `<your-project>/.agents/skills/` (workspace-only).

### OpenAI Codex (CLI & Desktop App)
- **Global install:** copy `skills/*` into `~/.codex/skills/` (or `%USERPROFILE%\.codex\skills\` on Windows).
- **Project install:** copy `skills/*` into `<your-project>/.agents/skills/`.

### Claude Code
- **Install as a plugin (`.claude-plugin/plugin.json` included):** copy or register the repo folder as a local plugin directory via `/plugin`, or copy `.claude-plugin/` + `skills/` into your plugin path.
- **Or install standalone skills:** copy `skills/*` into `~/.claude/skills/` (global) or `<your-project>/.claude/skills/` (project).

### Cursor
- Copy `skills/*` into `~/.cursor/skills/` (global) or `<your-project>/.cursor/skills/` (project), or reference individual `SKILL.md` files inside `.cursor/rules/`.

### Windsurf · GitHub Copilot · Any `SKILL.md` Agent
- Copy `skills/*` into `<your-project>/.agents/skills/`, `.windsurf/skills/`, or `.github/skills/`, or attach `skills/doomv-studio/SKILL.md` directly in your prompt.

---

## Ready-to-Use Starter Prompts

Copy any prompt below after installing the pack:

1. **Long-Form Megalophobia Film (`16:9`):**
   > *"Use `doomv-studio` to design and build Chapter 1 of a 16:9 megalophobia disaster short film with Blender `.glb` skyscrapers, a `1.70 m` first-person POV rig, volumetric cloud layers, and Remotion post-processing."*
2. **Animated "What If" Comic Battle (`9:16`):**
   > *"Use `doomv-studio` and `shorts-production` to storyboard and render a 90s vertical 'What If' battle with cel-shaded bold-ink 2D rigs in a 3D arena, animated on twos with 2-frame hit-stops."*
3. **Clay-Vinyl Stop-Motion Story (`9:16`):**
   > *"Use `doomv-studio` Clay-Vinyl Diorama mode to build a 6-shot look-dev sheet in Blender EEVEE (`AgX - Punchy`), render character action on twos (`15 -> 30 fps`), and enforce quoted-only lip-sync."*
4. **Broadcast Audio & Spatial Mix (`48 kHz`):**
   > *"Use `broadcast-audio-mastering` to synthesize CPU Kokoro narration with `Pedalboard` vocal EQ, sidechain-duck the ambient music bed, and master to `-14.5 LUFS` / `<= -1.0 dBTP`."*

---

## Hardware-Tier Scaling Built In

Every workflow in `doomv-studio` adapts cleanly across hardware tiers:
- **Low-VRAM (`<= 4 GB` VRAM, 4-core CPU, 16 GB RAM):** `@remotion/three` (`ANGLE D3D11`, `concurrency: 1`), lightweight headless Blender `.glb` exports (`<= 250k` tris), CPU INT8 `kokoro-onnx` / `faster-whisper`, disk-backed `np.memmap` mixing, and decoupled bundle -> render passes.
- **Mid-Range (`6–12 GB` VRAM, 6–8 cores, 32 GB RAM):** Native Blender EEVEE full-sequence renders, `concurrency: 2–3`, and richer volumetric effects.
- **High-VRAM (`16+ GB` VRAM):** Cycles hero passes, parallel multi-chapter renders, and optional local neural helpers.
