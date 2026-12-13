---
name: doomv-studio
description: Create and verify original DOOMV animated vertical Shorts (1080x1920) and long-form widescreen cinema films (1920x1080, 10-12 min) with source-checked comics/science lore, DOOMV Doctor-Doom bold-ink 2D characters inside Blender 5.2/.glb 3D environments, and 48 kHz spatial audio mastering.
---
# DOOMV Studio

1. Check footage references at representative times and around cuts. Decode motion, staging, capture, timing and sound without copying artwork, shot design or branding. Note missing and duplicate sources.
2. Anchor the claim in the exact film scene or comic issue. Separate confirmed lore, established real-world science, original fictional assumptions, and speculative consequences in a claim-by-claim research ledger. Do not add unverified feats or invented physics/timeline predictions as facts.
3. For vertical Shorts, write hook → context → evidence → escalation → payoff. For long-form speculative disaster/first-contact films (`10–12 min`), structure chapters along `HOOK → IMMERSION → CURIOSITY → DISCOVERY → ESCALATION → REVELATION → HUMAN CONFLICT → PAYOFF`, alternating spectacle with intimate human scenes and 3–8 second silent holds.
4. Preserve DOOMV's established Doctor-Doom illustrated identity (`channels/doomv12/doom-shinobi-takeover/`): `#1c1422` bold-ink outlines, two-tone cel shading, grounded shoes, 2-bone analytical IK limbs, subtle eye/brow/blink acting, and distinct hairstyles/silhouettes inside textured 3D environments. Never use `forgetmenot` or Roblox/blocky chibi characters.
5. Author reusable 3D architecture, interiors, spacecraft, and megastructures cleanly via headless Python `bpy` (`Blender 5.2.1 LTS`) saved to `.blend` + `.glb`, paired with FFmpeg/Kokoro/Pedalboard locally. Review third-party repos before installation; reject `CC-BY-NC` or unverified weights and high-VRAM dependencies that exceed local GPU headroom.
6. Enforce mandatory visual proof gates (representative tests + thumbnails inspected as actual rendered images) before full sequence rendering. Check clipping, floor contact, horizon/ground plane overlaps, scale sightlines, hand intersections, subtitle legibility, black/frozen frames, and audio loudness.
7. Only upload or publish after explicit user approval of the final master. Respect `"do not upload automatically"` directives with `privacy: "private"` local packaging.

---

## Hybrid Widescreen Cinema Pipeline (`@remotion/three` + Blender 5.2 `.glb`)

Validated end-to-end on `galactus-irl-001` (`1920 × 1080`, `30 FPS`, `20,257` frames / `675.23s`, `Ryzen 3 3200G`, `16 GB RAM`, `GTX 1060 3GB`):

1. **Compositor Setup (`postprocessing` + R3F):**
   - Put `EffectComposer` rendering inside `useFrame(..., 1)` (never only inside `useEffect`, or R3F's priority-0 `gl.render()` overwrites the passes) with `noInkFallback(root)` keeping sky/clouds/billboards on layer `NOINK`.
   - Keep separate `EffectPass` passes for convolution effects: `RenderPass` -> `InkPass` -> `EffectPass(camera, lens.pre)` -> `EffectPass(camera, lens.main)` -> `EffectPass(camera, bloom, tone, grade)` with `preserveDrawingBuffer: true`, `multisampling: 2`, and unmount `dispose()`.
   - For frame-0 `renderStill` thumbnails, invoke a synchronous `comp.render(1 / 30)` inside the asset `onReady` callback before `requestAnimationFrame(() => continueRender(handle))` so frame 0 never captures an empty buffer.
2. **Megalophobia Colossus & Scale Integration:**
   - Never paste a flat 2D sprite cutout into the sky. Build an articulated multi-part 3D-displaced relief rig (`Torso` barrel curve + independent pivoting `Galactus_Head` with C-horn/cranial Z-displacement) using flood-fill mirror-symmetric RGBA albedo (`zero` shadowed-side alpha holes), Sobel+macro tangent-space normal maps, and dual white-core + blue-flare emissive maps, saved to `.blend` + `.glb`.
   - Enable `fog: true` on sky/colossus materials, clamp metallic sheen (`metalness <= 0.25`, `roughness >= 0.46`), add a camera-anchored atmospheric rim fill light, wrap translucent multi-altitude cloud planes (`0.34` front / `0.42` back opacity) both in front of and behind the colossus, widen distant skyline bays while keeping foreground towers flanking left/right, and align moving aircraft (e.g., `15.2 m` helicopter) strictly along the telephoto `camPos -> eyes` sightline.
3. **1.70 m First-Person Rig & Widescreen Typography:**
   - Model subtle walking/breathing bob (`1.65–1.75 m` eye height) with animated foreground SVG/2D arms, curtain pulls, steering wheel, doorway reach, and contextual smartphone screens (`<= 68` chars/clause).
   - Keep `1920 × 1080` cinema subtitles clean (`45 px`, max 2 lines, auto-hidden on silent holds) and use `[FICTIONAL SIMULATION]` badges plus non-EAS tones (`520 + 780 Hz`, outside `853/960 Hz`).

---

## Low-Commit Windows Production Safeguards

1. **Drive & Commit Discipline:** Pin `TEMP`, `TMP`, `TMPDIR`, and `REMOTION_TMP` to `<workspace>\.cache\...` on a secondary drive (e.g., `D:`) when `C:` free space is tight so Windows `pagefile.sys` never starves Chrome, Blender, or Python.
2. **Decoupled Webpack + Chrome:** Run `bundle()` cleanly in a standalone script (`bundle_film.mjs` outputting to `D:`) and exit before running `renderMedia()` (`concurrency: 1`, `chromiumOptions: { gl: "angle" }`), avoiding simultaneous Webpack V8 heap + WebGL commit spikes.
3. **Crash-Recoverable Chapter Render:** Render long-form films chapter-by-chapter (`ch01`..`ch13`), probing exact `nb_frames == ch.frames` on each chapter so restarts skip completed chapters cleanly, then run lossless H.264 stream-copy `concat` + `48 kHz` stereo `256k` AAC mux with `+faststart`.
4. **Shared Canvas2D Caching:** Cache procedural architectural `HTMLCanvasElement`s by material key separately from `THREE.CanvasTexture` repeat instances to avoid memory bloat during progressive city blackouts.

---

## Isolated Audio & 10-Stem Spatial Mixing

1. **Per-Chapter TTS Subprocesses:** Synthesize each chapter in an isolated child Python process using `kokoro-v1.0.int8.onnx` (`am_michael`, `am_fenrir`) with `enable_mem_pattern = False`, `<= 68` char clauses, a single reused `Pedalboard` chain, and `tts_cache/` per-chapter resume JSONs so ONNX commit frees cleanly after every chapter.
2. **Disk-Backed `np.memmap` 10-Stem Bus:** Build all 10 `48 kHz` stereo stems (`01_narration` .. `10_emergency`) via disk-backed `float32` memmaps on `D:`, compute `0.18s` centered vocal sidechain ducking in `10s` blocks, apply `3.8s` ending dead silence where scripted, and run 2-pass FFmpeg EBU R128 `loudnorm` (`I=-14.8:TP=-1.3:LRA=9`, targeting `-14` to `-16 LUFS` integrated and `<= -1.0 dBTP`), then decode-verify the muxed MP4 (`ffmpeg` null + `blackdetect` + `ebur128=peak=true`).

---

## Directed-Acting & Vertical Shorts Gates (Blender 4.3 / 5.x)

1. Confirm references are distinct with duration/hash. Snapshot before/after cuts and compare real motion to reference. Keep linked character rigs under `assets/`/`blender/`, never redesigning characters per shot.
2. Check side and 3/4 views for grounded feet, clean prop grips, 5-frame anticipation/contact/release, and eye-led turns; solve body/prop distance before stretching limbs.
3. For 9:16 Shorts (`1080 × 1920`, `30 fps`, H.264/AAC), verify phone-scale readability, zero caption overlap on faces/platform UI, and `-14 to -16 LUFS` after AAC encode before requesting explicit upload approval.

### POV and memory sequences

- Keep a single scripted rig for the stage, POV camera and model. The working example is `channels/doomv12/penance-stare-001/stage.py`. Keep right-handed transforms consistent when converting Y-up positions to Blender Z-up. Insert a key on either side of hard cuts.
- Audition local voices on a full sentence, a name and a difficult term. Align the selected performance to the supplied transcript. Correct split names before grouping words and keep caption overrides separate from the SRT.
- For a portal, render the destination camera to a second color target. Use that view inside the opening, then expand the boundary until the same camera fills the frame. Keep the camera clock continuous. Check the outgoing frame, crossing and incoming frame for solid fills.
- Drive tire spin by travel divided by radius. Keep ignition on the circumference separate from spoke motion. Render wheel close-ups before finalizing material intensity. Split wet pavement into rough and pooled areas.
- Inspect a phone-scale strip of the whole cut and scan decoded frames for large adjacent and reversing luma changes. Review motion around outliers. Treat the scan as a locator, never as proof of no flicker. Recheck the encoded audio after every remix.
- For low VRAM, the local OpenGL pass uses 4x multisampling, stable geometry, separate mirrored and portal targets, and recoverable shot encodes. Blender exports are editable motion layouts. Keep the final shader and caption sources beside them.

