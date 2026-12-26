# Recoil Forge — Lag-Proof 3-Tier Impact Studio

**Tune once for Light / Heavy / Critical weight morphing · Baked 12-key Unity & Godot assets**
**세팅 1번으로 약타·강타·크리티컬 질감 자동 변이 · 스마트 12키 Unity/Godot 에셋 즉시 출력**

---

## 1. Landing Page (GitHub Pages)

`index.html` is a **static landing page only** — it contains no solver math, no ODE code, and no internal parameters. It previews pre-baked sample curves and links to the Windows build.

- **Live:** https://arcana-sys.github.io/recoil-forge/
- **Language:** append `?lang=en` or `?lang=ko` to force a language (otherwise it follows the browser language).
- **Note:** the full interactive solver is distributed only as the Windows desktop edition below.

---

## 2. Windows Standalone Desktop Edition (`RecoilForge_v1.exe`)

On launch, the app starts a local server at `http://127.0.0.1:8001` and opens in your browser.
Keep the console window open while you work — closing it exits Recoil Forge.

### Windows SmartScreen Notice (Unsigned Binary)

Because `RecoilForge_v1.exe` is an indie release without a commercial EV code-signing certificate, Windows Defender SmartScreen may display *"Windows protected your PC"*:
1. Click **More info** (*추가 정보*).
2. Click **Run anyway** (*실행*).

### Verify SHA-256 Checksum (`SHA256SUMS.txt`)

Every release includes `SHA256SUMS.txt` generated at build time. Verify integrity before running:

**Windows (PowerShell):**
```powershell
Get-FileHash .\RecoilForge_v1.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

**macOS / Linux / Git Bash:**
```bash
sha256sum -c SHA256SUMS.txt
```

---

## 3. Core Highlights

- **Amplitude-Dependent Weight Morphing:** A single weapon preset automatically scales peak hang-time (`~120ms / 7f` Light → `~180ms / 11f` Heavy → `~260ms / 16f` Critical) and suppresses excessive rebound on heavy impacts.
- **3fps Lag-Bomb & 20-Hit Spam Protection:** Bounded internal state guarantees zero explosion or clipping under severe frame drops (`dt = 0.333s`).
- **Analytic-Tangent 12-Key Compression:** Exports clean, lightweight **Unity `.anim`** (`AnimationClip`) and **Godot 4 `.tres`** (`Curve`, `format=3`) files with `< 0.4%` Hermite curve error, plus baked `JSON`, `CSV`, and one-click `CSS linear()` clipboard copy.

---

## 4. Quick Import Guide

- **Unity:** Drag `unity/<preset>_crit.anim` into your `Assets/` folder and assign it to an `Animator` or `Animation` component (default bound property: `m_LocalPosition.z`).
- **Godot 4:** Drag `godot/<preset>_crit.tres` into `res://` and sample it via `curve.sample_baked(t)` in GDScript.

---

## 5. Repository Layout

| Path | What it is |
| --- | --- |
| `index.html` | Static landing page (no solver code) |
| `preview.png` | Social link preview image |
| `README.md` | This file |
| GitHub Releases | `RecoilForge_v1.exe` + `SHA256SUMS.txt` |
