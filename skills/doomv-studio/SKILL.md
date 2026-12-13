---
name: doomv-studio
description: Produce and verify original DOOMV animated Shorts (1080x1920) and long-form widescreen films (1920x1080, 10-12 min) with visual animation style samples, hardware-tier scaling guides (low-VRAM <= 4 GB through 16+ GB), Blender .glb 3D worlds, 48 kHz spatial audio mastering, and starter templates.
---

# DOOMV Studio

## 1. Core Studio Rules

1. Check footage references at representative times and around cuts. Decode motion, staging, capture, timing, and sound without copying artwork, shot design, or branding. Note missing and duplicate sources.
2. Anchor claims in the exact film scene, comic issue, or scientific paper. Separate **confirmed lore**, **established real-world science**, **original fictional assumptions**, and **speculative consequences** in a claim-by-claim research ledger. Never present invented physics or timelines as facts.
3. For vertical Shorts (`9:16`), structure `hook → context → evidence → escalation → payoff`. For long-form speculative disaster/first-contact films (`10–12 min`, `16:9`), structure chapters along `HOOK → IMMERSION → CURIOSITY → DISCOVERY → ESCALATION → REVELATION → HUMAN CONFLICT → PAYOFF`, alternating spectacle with intimate human scenes and `3–8 s` silent holds.
4. Preserve DOOMV's signature illustrated identity: `#1c1422` bold-ink outlines, two-tone cel shading, grounded shoes, 2-bone analytical IK limbs, subtle eye/brow/blink acting, and distinct hairstyles/silhouettes inside textured 3D environments. Never use blocky/voxel chibi silhouettes unless explicitly requested.
5. Author reusable 3D architecture, interiors, spacecraft, and megastructures cleanly via headless Python `bpy` (`Blender 5.2+ LTS`) saved to `.blend` + `.glb`, paired locally with FFmpeg, Kokoro ONNX, and Pedalboard. Audit third-party repos before installation; reject `CC-BY-NC` weights and high-VRAM dependencies that exceed target GPU headroom.
6. Enforce mandatory visual proof gates (representative test sequences + thumbnails inspected as actual rendered images) before full sequence rendering. Check clipping, floor contact, horizon/ground plane overlaps, scale sightlines, hand intersections, subtitle legibility, black/frozen frames, and audio loudness.
7. Only upload or publish after explicit user approval of the final master. Respect `"do not upload automatically"` directives with `privacy: "private"` local packaging.

---

## 2. Visual Style Showcase & Animation Router

Pick the visual style that fits the story and render stack:

| Style | Format | Recommended Stack | Visual Signature |
| :--- | :--- | :--- | :--- |
| **1. Cosmic Scale / Disaster / Megalophobia Cinema** | `16:9` `1080p30` (`10–12 min`) | Blender `.glb` sets + 2.5D Z-displaced relief hero + `@remotion/three` (`InkPass`, `LensBlur`, `Bloom`, `CinematicGrade`) | `1.70 m` POV rig, `20–24 mm` vs `100–160 mm` lens dichotomy, cloud sandwiches, Rayleigh haze floor. |
| **2. Comic / Anime "What If" Story Shorts** | `9:16` / `16:9` (`75–115 s`) | `@remotion/three` + Canvas2D `Pen` cel-shaded rigs (`#1c1422` ink, 2-bone IK) + aura VFX | On-twos character poses, 2-frame hit-stops, quoted-only lip-sync, B&W ink impact frames. |
| **3. Tactile 3D Clay-Vinyl Stop-Motion Diorama** | `9:16` / `16:9` (`30–90 s`) | Blender EEVEE (`AgX - Punchy`, tilt-shift DoF, `<= 150k` tris, `1K–2K` packed textures) + HyperFrames/GSAP | Character action **on twos (`15 fps -> 30 fps`)**, rounded clay rigs, whip-pans & live HUD callouts. |
| **4. Fast Kinetic Motion Graphics / Explainers / Lore HUD** | `9:16` / `16:9` (`30–90 s`) | HyperFrames + GSAP articulated SVG rigs + 3D CSS comic-panel cards | Crisp bold-ink panel split-screens, SVG line-boil, kinetic callouts, fast iteration. |
| **5. First-Person POV / Portal / Memory-Dive Sequences** | `9:16` / `16:9` | Single scripted OpenGL/Three.js stage (`stage.py`) with dual color render targets + `4x` MSAA | Continuous camera clock through mirror/portal transitions, wet/pooled pavement roughness, luma-flicker QA. |
| **6. 2.5D Illustrated Manga / Painterly Parallax Hybrid** | `9:16` / `16:9` | Layered foreground/midground/sky plates + normal/rim light sweep + puppet-pin cloth drift + dust embers | Lowest GPU cost with high hand-painted line quality, shallow rack focus, atmospheric embers. |

### Sample Screenshots

#### 1. Cosmic Scale / Megalophobia Cinema (`Blender .glb` + 2.5D Sculpted Relief + `@remotion/three`)
Use when scale, weather occlusion, and grounded `1.70 m` human perspective matter most.
![Megalophobia skyline reveal sample](samples/01-megalophobia-cinema.jpg)

#### 2. Comic / Anime "What If" 3D + Cel Hybrid (`#1c1422` Ink Rigs Inside 3D Worlds)
Use for multi-act superhero/anime battles with aura particles, cel-shaded characters, and clear staging.
![Comic anime 3D cel hybrid battle sample](samples/02-whatif-3d-cel-hybrid.jpg)

#### 3. Tactile 3D Clay-Vinyl Stop-Motion Diorama (`Blender EEVEE AgX` On-Twos + HyperFrames)
Use for miniature story worlds rendered on twos (`15 -> 30 fps`) with expressive tilt-shift look-dev sheets.
![Clay-vinyl diorama 6-shot lookdev sample](samples/03-clay-vinyl-diorama.jpg)

#### 4. Fast Kinetic Motion Graphics & Split-Screen Lore Cards (`HyperFrames + GSAP`)
Use for fast comparison explainers, power-scaling breakdowns, and bold comic-panel typography.
![Kinetic split-screen comparison sample](samples/04-kinetic-motion-cards.jpg)

#### 5. First-Person POV, Dual-Target Portals & Memory Dives (`OpenGL / Three.js Stage`)
Use for portal crossings, wet/pooled reflections, eye-to-eye beams, and continuous camera clocks.
![POV portal and wet reflection sample](samples/05-pov-portal-sequence.jpg)

#### 6. 2.5D Illustrated Manga / Painterly Parallax Hybrid (Layered Ink Plates + 3D Rooftops)
Use when ultra-detailed illustrated characters need fast turns over lightweight 3D skyline backdrops.
![2.5D illustrated characters over 3D rooftop sample](samples/06-25d-illustrated-parallax.jpg)

---

## 3. General Hardware-Tier Scaling Guide

| Hardware Tier | Sweet Spot (Run Here) | Recommended Settings & Limits |
| :--- | :--- | :--- |
| **Low-VRAM / Entry (`<= 4 GB` VRAM, 4-core CPU, 16 GB RAM)** | `@remotion/three` WebGL (`ANGLE D3D11`), headless `blender -b -P` `.glb` exports (`<= 250k` tris), CPU INT8 `kokoro-onnx` & `faster-whisper`, disk-backed `np.memmap` audio mixing, `h264_nvenc` / hardware previews. | Decouple Webpack bundling (`bundle()` exits before Chrome launches), set `concurrency: 1`, skip `6–16 GB` local diffusion video/audio models (`Chatterbox`, `FoleyCrafter`, `See2Sound`, local `Wan`/`LTX`/`AnimateDiff`) and full-film Cycles path-tracing. |
| **Mid-Range (`6–12 GB` VRAM, 6–8 core CPU, 32 GB RAM)** | Native Blender EEVEE full sequences, `concurrency: 2–3` Remotion renders, denser volumetric shaders, optional local neural voice/alignment helpers. | Cap texture atlases at `2K`, render crash-recoverable chapter chunks, and verify decoded loudness/luma strips after final mux. |
| **High-VRAM (`16+ GB` VRAM)** | Cycles hero shots, local diffusion B-roll/audio helpers, parallel multi-chapter renders, higher MSAA/shadow cascades. | Still isolate TTS/diffusion sub-processes cleanly and audit third-party model licenses (`reject CC-BY-NC`) before distribution. |

**Storage & Temp Hygiene:** Whenever system drive space is tight, pin `TEMP`, `TMP`, `TMPDIR`, `REMOTION_TMP`, `PIP_CACHE_DIR`, `HF_HOME`, and `NPM_CONFIG_CACHE` to `<workspace>\.cache\...` on your largest scratch drive so virtual memory / pagefile growth never starves Chrome, Blender, or Python.

---

## 4. High-Budget Craft Tricks (Minimal GPU Cost)

1. **2.5D Sculpted Relief Rig (Colossus Technique):** Turn high-detail 2D hero art into an articulated Z-displaced 3D relief mesh (`Torso` barrel curve + independent pivoting `Head`) using mirror-symmetric flood-fill RGBA albedo (`zero` shadowed-side alpha holes), Sobel+macro tangent-space normal maps, and selective emissive eye/energy maps (`< 5 MB` `.glb`).
2. **Animate on Twos Over Smooth 30 FPS Camera:** Step character limbs, capes, and cloth at `12–15 fps` while updating the camera dolly/tilt smoothly every `30 fps` frame for tactile *Spider-Verse*/anime weight without double-rendering physics.
3. **1–2 Frame Impact Flashes & Hit-Stops:** Freeze action for `2–3` frames on strikes or seismic revelations, flash 1 inverted/high-contrast B&W ink frame + radial speed lines, and trigger a `0.15–0.35°` damped dual-octave camera tremor.
4. **Atmospheric Cloud Sandwiches & Haze Floors:** Never paste a flat sprite into an empty sky. Enable `fog: true`, clamp metallic sheen (`metalness <= 0.25`, `roughness >= 0.46`), wrap translucent multi-altitude cloud planes (`0.34` front / `0.42` back opacity) both in front of and behind megastructures, lift distant shadows to atmospheric haze (`#4a536e` daylight, `#3d3559` dusk), and fly foreground scale anchors (`15.2 m` helicopter) strictly along the telephoto `camPos -> eyes` sightline.
5. **Shared Canvas2D Caching & Geometry Instancing:** Cache procedural architectural `<canvas>` generators (`512×512`–`512×1024`) by material key separately from `THREE.CanvasTexture` repeat instances, and batch repeating streetlights/windows/cars into `THREE.InstancedMesh` to prevent V8/VRAM leaks during city-wide blackouts.
6. **Zero-VRAM Cinema Audio Psychology:** Compute rich spatial acoustics in pure NumPy/SciPy: distance air-absorption low-pass filters (`180 Hz` interior window occlusion), bearing-matched stereo ILD panning, delayed shockwave arrivals (`distance / 343 m/s`), `0.18 s` centered vocal sidechain ducking, non-EAS simulation alert tones (`520 + 780 Hz`, outside `853/960 Hz`), and `3–8 s` silent awe holds.

---

## 5. Hybrid Widescreen Pipeline & Crash-Recoverable Safeguards

### Compositor (`@remotion/three` + `postprocessing`)
- Execute `EffectComposer.render()` inside `useFrame(..., 1)` (never solely inside `useEffect`, or R3F's priority-0 `gl.render()` overwrites post-FX) with `noInkFallback(root)` assigning sky/clouds/billboards to layer `NOINK`.
- Keep convolution effects in separate passes: `RenderPass` -> `InkPass` -> `EffectPass(camera, lens.pre)` -> `EffectPass(camera, lens.main)` -> `EffectPass(camera, bloom, tone, grade)` with `preserveDrawingBuffer: true`, `multisampling: 2`, and strict `dispose()` on unmount.
- For Frame-0 `renderStill` thumbnails, invoke a synchronous `comp.render(1 / 30)` inside the asset `onReady` callback before `requestAnimationFrame(() => continueRender(handle))`.
- Use a `1.65–1.75 m` eye-height first-person rig (`20–24 mm` wide immersion vs `100–160 mm` compressed skyline) with animated 2D foreground arms, curtain pulls, steering wheel, and smartphone inserts; keep cinema subtitles clean (`45 px`, max 2 lines, hidden on silent holds) and tag hypothetical UI/broadcasts `[FICTIONAL SIMULATION]`.

### Crash-Recoverable Chapter Execution
- **Decouple Bundle from Render:** Run `bundle()` cleanly in a standalone script (`bundle_film.mjs`) and exit before running `renderMedia()` (`concurrency: 1` for low VRAM, `chromiumOptions: { gl: "angle" }`).
- **Chapter-by-Chapter Checkpoints:** Render long-form films per chapter (`ch01`..`ch13`), probing exact `nb_frames == ch.frames` so restarts skip completed chapters, then run lossless H.264 stream-copy `concat` + `48 kHz` stereo `256k` AAC mux with `+faststart`.

### Isolated Audio & 10-Stem Spatial Mixing
- **Per-Chapter TTS Subprocesses:** Synthesize each chapter in an isolated child Python process using `kokoro-v1.0.int8.onnx` with `enable_mem_pattern = False`, `<= 68`-char clauses, one reused `Pedalboard` chain, and `tts_cache/` per-chapter resume JSONs so ONNX commit releases cleanly between chapters.
- **Disk-Backed `np.memmap` 10-Stem Bus:** Allocate all 10 `48 kHz` stereo stems (`01_narration` .. `10_emergency`) via `float32` memmaps in `<workspace>\.cache\...`, run `0.18 s` centered vocal sidechain ducking in `10 s` blocks, apply scripted ending silence, master with 2-pass FFmpeg EBU R128 `loudnorm` (`I=-14.8:TP=-1.3:LRA=9`, target `-14` to `-16 LUFS`, `<= -1.0 dBTP`), and decode-verify (`ffmpeg` null + `blackdetect` + `ebur128=peak=true`).

---

## 6. Directed-Acting, Vertical Shorts & POV Gates

### Vertical Shorts (`9:16`, Blender 4.3 / 5.x + Canvas2D)
1. Confirm references are distinct with duration/hash. Snapshot before/after cuts and compare real motion to reference. Keep linked character rigs under `assets/` / `blender/`, never redesigning characters per shot.
2. Check side and 3/4 views for grounded feet, clean prop grips, 5-frame anticipation/contact/release, and eye-led turns; solve body/prop distance before stretching limbs.
3. For `9:16` Shorts (`1080 × 1920`, `30 fps`, H.264/AAC), verify phone-scale readability, zero caption overlap on faces/platform UI, quoted-only lip-sync, and `-14 to -16 LUFS` after AAC encode before requesting upload approval.

### POV, Portal & Memory Sequences
- Keep a single scripted rig module (e.g., `stage.py`) for the stage, POV camera, and character models. Keep right-handed transforms consistent when converting Y-up positions to Blender Z-up, and insert a key on either side of hard cuts.
- Audition local voices on a full sentence, a name, and a difficult term. Align to the supplied transcript, fix split names before grouping words, and keep caption overrides separate from the SRT.
- For portals, render the destination camera to a second color target, sample that view inside the opening, and expand the boundary until the second camera fills the frame while keeping the camera clock continuous; inspect outgoing, crossing, and incoming frames for solid fills.
- Drive tire spin by `travel / radius`, keep wheel ignition separate from spoke rotation, split wet pavement into rough and pooled zones, and scan decoded frames for adjacent/reversing luma flicker before final master review.

---

## 7. Copy-Paste Starter Samples

### Sample 1 — Portable Cache Pinning & Preflight (`PowerShell`)
Run before heavy Blender, Remotion, Kokoro, or FFmpeg batches so scratch stays in `<workspace>\.cache\`:

```powershell
$WorkspaceRoot = (Get-Location).Path
$CacheRoot = Join-Path $WorkspaceRoot ".cache"
$TmpDir = Join-Path $CacheRoot "temp"
New-Item -ItemType Directory -Force -Path $TmpDir | Out-Null

$env:TEMP = $TmpDir; $env:TMP = $TmpDir; $env:TMPDIR = $TmpDir
$env:REMOTION_TMP = Join-Path $CacheRoot "remotion_tmp"
$env:PIP_CACHE_DIR = Join-Path $CacheRoot "pip"
$env:NPM_CONFIG_CACHE = Join-Path $CacheRoot "npm"

Get-CimInstance Win32_LogicalDisk -Filter "DriveType=3" |
  Select-Object DeviceID, @{n='FreeGB';e={[math]::Round($_.FreeSpace/1GB,2)}}
nvidia-smi --query-gpu=name,memory.free,memory.total --format=csv
```

### Sample 2 — Hardware Preview vs. Final `libx264` Master & QA (`FFmpeg`)

```powershell
# 1. Fast NVIDIA NVENC hardware preview (WIP review & contact-sheet turnarounds)
ffmpeg -y -i input.mp4 -c:v h264_nvenc -preset p4 -cq 19 -pix_fmt yuv420p -c:a aac -b:a 192k preview_nvenc.mp4

# 2. Final YouTube master encode (lossless concat + 48 kHz AAC + faststart)
ffmpeg -y -f concat -safe 0 -i chapters.txt -i final_audio_master.wav `
  -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -b:a 256k -ar 48000 -ac 2 -movflags +faststart master_final.mp4

# 3. Mandatory null-decode + black-frame + EBU R128 loudness QA gate
ffmpeg -v error -i master_final.mp4 `
  -vf "blackdetect=d=0.2:pix_th=0.05" -af "ebur128=peak=true" -f null - 2>&1
```

### Sample 3 — Low-VRAM `@remotion/three` Compositor & Decoupled Renderer (`TypeScript`)

```tsx
import { useEffect, useRef } from "react";
import { useFrame, useThree } from "@react-three/fiber";
import { EffectComposer, RenderPass, EffectPass, BloomEffect } from "postprocessing";

// 1) Inside Scene component: keep EffectComposer in priority-1 useFrame & clean up on unmount
export function LowVramComposer({ ready, onReady }: { ready: boolean; onReady: () => void }) {
  const { gl, scene, camera, size } = useThree();
  const compRef = useRef<EffectComposer | null>(null);

  useEffect(() => {
    const comp = new EffectComposer(gl, { multisampling: 2 });
    comp.addPass(new RenderPass(scene, camera));
    // Keep multiple convolution effects in SEPARATE EffectPass instances:
    comp.addPass(new EffectPass(camera, new BloomEffect({ intensity: 0.45, luminanceThreshold: 0.85 })));
    comp.setSize(size.width, size.height);
    compRef.current = comp;
    return () => { comp.dispose(); compRef.current = null; };
  }, [gl, scene, camera, size.width, size.height]);

  useEffect(() => {
    if (ready && compRef.current) {
      compRef.current.render(1 / 30); // Guarantees deterministic Frame-0 renderStill capture
      onReady();
    }
  }, [ready, onReady]);

  useFrame((_, delta) => { compRef.current?.render(delta); }, 1);
  return null;
}

// 2) Render script: run bundle() in one Node process and exit, then renderMedia() in the next:
// await renderMedia({
//   composition, serveUrl, codec: "h264", crf: 17, concurrency: 1,
//   chromiumOptions: { gl: "angle" },
//   outputLocation: outMp4,
// });
```

### Sample 4 — Animate on Twos + Hit-Stop + Impact Flash + Handheld Drift (`TypeScript`)

```ts
// Step character rigs at 15 fps ("on twos" at 30 fps) while keeping camera motion silky 30 fps:
export const onTwosFrame = (frame: number, step = 2): number => Math.floor(frame / step) * step;

// 2-frame impact hit-stop + high-contrast flash + damped handheld trauma:
export function beatJuice(frame: number, impactFrame: number) {
  const dt = frame - impactFrame;
  const hitStop = dt >= 0 && dt < 2; // Freeze character pose for frames 0..1
  const impactFlash = dt === 0 || dt === 1; // Flip B&W ink invert for 1-2 frames
  const decay = dt >= 0 ? Math.exp(-dt * 0.28) : 0;
  const pitchShakeDeg = decay * Math.sin(frame * 2.1) * 0.35;
  const yawDriftDeg = Math.sin(frame * 0.043) * 0.18 + Math.cos(frame * 0.071) * 0.09;
  return { hitStop, impactFlash, pitchShakeDeg, yawDriftDeg };
}
```

### Sample 5 — Zero-VRAM Per-Chapter `kokoro-onnx` Subprocess + `np.memmap` Bus (`Python`)

```python
from pathlib import Path
import numpy as np
import onnxruntime as ort
from kokoro_onnx import Kokoro

CACHE = Path(".cache")
so = ort.SessionOptions()
so.enable_mem_pattern = False  # Prevents arena RAM creep across clauses in child subprocesses
kokoro = Kokoro(
    str(CACHE / "models/kokoro/kokoro-v1.0.int8.onnx"),
    str(CACHE / "models/kokoro/voices-v1.0.bin"),
)

# Pre-allocate multi-stem 48 kHz stereo mixes on disk instead of >3 GB float32 arrays in RAM:
n_samples = 48000 * 675  # 11m 15s @ 48 kHz
stem_bus = np.memmap(str(CACHE / "temp/master_bus.f32"),
                     dtype=np.float32, mode="w+", shape=(n_samples, 2))
```

### Sample 6 — Shot-List Blueprints (Two Reusable 10s Sequences)

```text
[Template A — 10s Megalophobia Skyline Reveal (16:9, 30 fps)]
  0.0-2.5s | 22mm Wide POV (1.70 m eye) | Apartment hand pulls curtain open; sunlit avenue + sliver of shadow crossing blocks.
  2.5-5.0s | 24mm Street Tilt-Up         | Pedestrians pause on twos; tilt passes rooflines behind foreground Stratus cloud band (0.34 opacity).
  5.0-7.8s | 135mm Telephoto Compression | Recon helicopter (15.2 m) crosses strictly along camPos -> glowing cosmic eyes at 3.6 km distance.
  7.8-10s  | Silent Hold + Low Sub Bass  | Zero narration; ambient city drops 6 dB; 24 Hz bedrock rumble swells; 2-frame breath stillness.

[Template B — 10s Anime / Comic "What If" Clash Beat (9:16, 30 fps)]
  0.0-2.5s | 35mm Low Dutch Angle        | Hero slides forward on twos (15 fps limbs); cel cape follows on 3-frame overlap drag.
  2.5-5.0s | 50mm Cut-In Close-Up        | Unblinking eyes narrow behind visor slits; quoted dialogue on exact word boundaries; zero narrator lip-sync.
  5.0-7.5s | Whip-Pan + 2f Hit-Stop      | 2-frame B&W inverted ink impact flash on shield parry + 0.35 deg camera shake; sparks in local space only.
  7.5-10s  | 24mm Grounded Aftermath     | Cracked pavement decals + kneeling dust settle; 110ms music drop right before final twist line.
```

---

## 8. Multi-Agent Install & Quick-Start Prompts

This skill follows the open `SKILL.md` standard and ships with both an Antigravity `plugin.json` and a Claude Code `.claude-plugin/plugin.json`:

| Agent | Drop-In Install Location |
| :--- | :--- |
| **Google Antigravity** | Copy bundle to `~/.gemini/config/plugins/doomv-ai-editor-skills/` (or `%USERPROFILE%\.gemini\config\plugins\doomv-ai-editor-skills\`), or copy `skills/*` into `~/.gemini/config/skills/` or `<project>/.agents/skills/` |
| **OpenAI Codex** | Copy `skills/*` into `~/.codex/skills/` (global) or `<project>/.agents/skills/` (project) |
| **Claude Code** | Install repo as plugin via `.claude-plugin/plugin.json`, or copy `skills/*` into `~/.claude/skills/` or `<project>/.claude/skills/` |
| **Cursor** | Copy `skills/*` into `~/.cursor/skills/` or `<project>/.cursor/skills/` |
| **Windsurf / Copilot / Others** | Copy `skills/*` into `<project>/.agents/skills/`, `.windsurf/skills/`, or `.github/skills/`, or attach `SKILL.md` directly |

### Trigger Prompts
- *"Use `doomv-studio` Megalophobia Cinema style to build a 16:9 skyline reveal shot with Blender `.glb` buildings, multi-layer clouds, and a `1.70 m` first-person camera rig."*
- *"Use `doomv-studio` Comic/Anime 3D+Cel style to animate a 90s vertical battle short on twos (`15 fps` limbs over `30 fps` camera) with 2-frame hit-stops."*
- *"Use `doomv-studio` Clay-Vinyl Diorama mode to generate a 6-shot Blender EEVEE (`AgX - Punchy`) look-dev sheet before rendering any animation."*
