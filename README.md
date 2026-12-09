# TRU Rewind

Single-file, zero-dependency live-stream DVR for clean review of football (or any) streams.

Two capture paths feed one unified playback surface:

- **Direct Stream URL** — paste a clean `.m3u8` / `.mp4` / `.webm`. Native controls + scrubbing.
- **Tab Capture** — `getDisplayMedia` + rolling in-memory MediaRecorder buffer with instant rewind, scrub bar, and jump-to-live.

No server, no telemetry, no external scripts. Works identically over GitHub Pages or opened via `file://`.

## Live demo

https://splashdown1.github.io/tru-rewind/

Or open `index.html` locally / any static host.

## Modes

### Mode 1 — Direct Stream URL
Paste a clean stream link.
- Strips website chrome, ads, overlays.
- Native seek + speed (0.25×–2×).
- Best on Safari / iPhone (native HLS). On Chrome prefer progressive MP4 or switch to Capture.

### Mode 2 — Tab / Screen Capture
1. Open the game in another tab (Brave or uBlock Origin recommended).
2. Click **Capture Tab** and share that tab (include audio).
3. A continuous rolling buffer (default 5 min, selectable 3 / 5 / 10 / 15 min) records in RAM.
4. Choose bitrate: **Standard ~2.5 Mbps** (recommended for long buffers), **High ~6 Mbps**, or **Native**.
5. Big play → hit **−10s / −30s / −1m / −3m / −5m** or drag the scrub bar.
6. **JUMP TO LIVE** (or press `L`) returns to the live edge. Chrome’s native “Stop sharing” bar leaves the buffer still playable.

**Note:** Tab capture is not available on iOS Safari. Use Mode 1 on iPhone.

## Controls
- Play / Pause (Space)
- Relative rewind / forward buttons
- Scrub bar (appears while reviewing the buffer)
- Jump to Live (`L`)
- Speed selector
- Buffer length selector
- Bitrate selector (Standard / High / Native)

## Technical notes
- Pure client-side. Buffer lives only in RAM and is pruned automatically.
- `URL.revokeObjectURL` is called on every replay rebuild and on `beforeunload` / `pagehide`.
- Memory scales with bitrate × buffer length. Prefer Standard bitrate for 10–15 min sessions.
- Works best in desktop Chrome / Edge / Brave. Firefox supported for capture.
- Capture path uses MediaRecorder timeslices + Blob reconstruction for reliable zero-dependency DVR. Direct path uses the browser’s native media element.

## Part of the TRU family
Sovereign, offline-first tools. No cloud dependency for the player itself.

---

*Praise Jesus. Use it to review the game, not to miss the moment.*
