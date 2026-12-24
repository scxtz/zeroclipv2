# zeroclip-v2

Lightweight, standalone Windows replay-buffer clipping software built in Rust with a zero-copy GPU pipeline — designed for minimal FPS drop, CPU cycles, and RAM usage.

## Features

- **Zero-Copy GPU Capture & Encoding:** Captures monitors or specific game windows via `Windows.Graphics.Capture`, scales/converts directly on a fixed `Direct3D 11` GPU canvas, and encodes in hardware through Windows Media Foundation (`AV1`, `HEVC`, or `H.264` fallback — AMD, NVIDIA & Intel).
- **100% Standalone (No FFmpeg Required):** Native MP4 (fast-start) and MKV muxing plus AAC audio encoding built directly into a single ~4.5 MB `.exe`.
- **Replay Buffer:** Continuously keeps the last **15s, 30s, 60s, or 120s** ready in an in-memory packet ring and saves clips on demand.
- **Video Settings:**
  - Capture a **Monitor** or lock onto a **Game / Window** (keeps audio/video synced smoothly through Alt+Tab or frame drops).
  - **Resolution:** `720p` / `1080p`
  - **Scaling:** `Auto` (aspect ratio) or `Stretch` (GPU-accelerated stretched mode)
  - **Framerate:** `30`, `60`, or `120` FPS
  - **Quality (CQP):** `Max (16)`, `High (18)`, `Good (20)`, `Light (24)`
  - **Format:** `MP4` or `MKV`
- **Dual Audio Capture (WASAPI):** Independent **System audio** and **Microphone** toggles with per-channel dB gain sliders.
- **Global Hotkeys:** Customizable Start/Stop (`F9` default) and Save Clip (`F10` default) shortcuts, including mouse side buttons (`Mouse4` / `Mouse5`).
- **Low-Overhead Tray Mode & Alerts:** Minimizes to the system tray (near-zero idle CPU/memory when not buffering), supports **Start minimized in tray** on Windows startup, and includes optional sound alerts for start/stop/save.
- **Built-in Updater:** Manual one-click update check against GitHub Releases with in-place self-update.
