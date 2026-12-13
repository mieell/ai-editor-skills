---
name: broadcast-audio-mastering
description: Free, offline-capable broadcast vocal synthesis and studio mastering workflow using Kokoro-82M ONNX (CPU), optional Edge-TTS neural voices, Spotify Pedalboard vocal FX, real WAV music/foley stems, and two-pass -14.5 LUFS FFmpeg normalization. Use when upgrading narration clarity, fixing 3 GB VRAM crashes, or mastering @doomv12 / AI Editor audio.
---

# Broadcast Audio Mastering (Free Local Pipeline on `D:`)

Replaces boxy, dry TTS or GPU-heavy OmniVoice runs with a clean studio vocal chain that runs fast on CPU and costs zero dollars.

## 1. Local Assets & Python Environment (Strictly `D:`)

- **Venv:** `d:\AI Editor\.venv\Scripts\python.exe` (`pedalboard`, `soundfile`, `kokoro-onnx`, `edge-tts`)
- **Reusable module:** `channels/doomv12/_voices/audio_studio.py`
- **Kokoro ONNX model cache:** `d:\AI Editor\.cache\models\kokoro\kokoro-v1.0.onnx` (with fallback `d:\AI Editor\.cache\kokoro\kokoro-v1.0.int8.onnx`) + `voices-v1.0.bin`
- **Temp rule:** Always set `$env:TEMP = "d:\AI Editor\.cache\temp"` and `$env:TMP = "d:\AI Editor\.cache\temp"` so zero temporary files touch `C:`.

## 2. Voice Selection

- **Locked `@doomv12` Default Narrator (Voice #4):** `edge-tts` `en-US-AndrewMultilingualNeural` (`rate="+4%"`, `pitch="-4Hz"`) mastered via `channels/doomv12/_voices/audio_studio.py` (`synthesize_narrator()`), outputting `48 kHz` / `-14.5 LUFS` / `<= -1.0 dBTP`.
- **Offline / CPU Fallback (`Kokoro-82M`):** Automatically used by `synthesize_narrator()` (`am_onyx`, `speed=1.02`) if `edge-tts` is offline, or available directly in seconds on CPU with clean consonant articulation (no GTX 1060 3 GB Vulkan fallback issues).
  - Recommended deep male narrators: `am_onyx`, `am_fenrir`, `am_michael`, `bm_george` (speed `1.00` to `1.04`).
- **Other Online Neural Options (`edge-tts`):** `en-US-ChristopherNeural` for expressive storytelling.
- **Character / Locked Anchor Legacy (`OmniVoice`):** Keep `voice_registry.py` (`04_doom_cinematic_bass` or character voices) when multi-speaker dialogue requires exact voice cloning, and still pass the raw take through `master_vocal_pedalboard()`.

## 3. Spotify `pedalboard` Studio Vocal Chain (`48 kHz`)

Process normalized mono speech through `master_vocal_pedalboard(samples_f32, sr)` in `audio_studio.py`:

1. `HighpassFilter(cutoff_frequency_hz=75.0)` — strips sub-bass rumble and plosive mud.
2. `NoiseGate(threshold_db=-46.0, ratio=3.0, attack_ms=2.0, release_ms=80.0)` — tightens inter-word silence.
3. `LowShelfFilter(cutoff_frequency_hz=135.0, gain_db=2.8, q=0.7)` — adds broadcast chest weight.
4. `PeakFilter(cutoff_frequency_hz=380.0, gain_db=-2.2, q=1.2)` — removes boxy synthetic TTS mid-range.
5. `HighShelfFilter(cutoff_frequency_hz=3800.0, gain_db=2.6, q=0.7)` — crisp presence on phone speakers.
6. `Compressor(threshold_db=-18.0, ratio=3.2, attack_ms=10.0, release_ms=95.0)` — glues dynamic swings so quiet endings stay audible.
7. `Reverb(room_size=0.14, damping=0.82, wet_level=0.045, dry_level=0.955, width=0.5)` — tiny untreated-dry-TTS cure without sounding echoey.
8. `Limiter(threshold_db=-1.5, release_ms=60.0)` — catches peaks cleanly before final mixdown.

## 4. Music Beds & Sidechain Mixing

- Prefer **real royalty-free WAV music stems** and real foley risers/impacts (`raw/` or channel `assets/sfx/`) over synthetic pure NumPy sine-wave drones whenever real stems exist.
- Sidechain duck the music bed smoothly (`120–140 ms` RMS envelope follower) underneath narration so vocals stay clearly in front, while keeping word-locked SFX impacts un-ducked on top.
- Insert intentional `0.20–0.30s` silence/bed drops right before twist reveal lines for retention.

## 5. Mandatory Mastering Verification (`ffprobe` + Two-Pass `loudnorm`)

Run FFmpeg two-pass `loudnorm` (`two_pass_loudnorm` in `audio_studio.py`) to guarantee:
- Format: **48,000 Hz stereo PCM WAV** (and AAC `192k` in final MP4)
- **Integrated Loudness:** `-14.5 LUFS` (accepted gate: `-16.0` to `-13.0 LUFS`)
- **True Peak:** `<= -1.0 dBFS` (target `-1.5 dBFS`)

## Quick Audition Command

```powershell
$env:TEMP = "d:\AI Editor\.cache\temp"; $env:TMP = "d:\AI Editor\.cache\temp"
.\.venv\Scripts\python.exe "d:\AI Editor\channels\doomv12\_voices\audio_studio.py" --audition
```
