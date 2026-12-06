# TRU Rewind

Single-file, zero-dependency GitHub Pages player for clean live streams + instant rewind.

Built for TRU: ad-free review of football (or any) streams with a rolling ~3-minute buffer.

## Live demo

Once GitHub Pages is enabled on this repo (Settings → Pages → Deploy from branch `main` / root):

**https://splashdown1.github.io/tru-rewind/**

Or open `index.html` locally / via any static host.

## Two modes

### Mode 1 — Direct Stream URL
Paste a clean `.m3u8`, `.mp4`, or `.webm` link.
- Strips all website chrome, ads, overlays
- Native controls + speed (0.25×–2×) + relative seek
- Best on Safari / iPhone (native HLS). On Chrome prefer progressive MP4 or switch to Capture.

### Mode 2 — Tab / Screen Capture
1. Open the game in another tab (use Brave or uBlock Origin to kill ads).
2. Click **Capture Game Tab / Window** and share that tab (include audio if desired).
3. A continuous MediaRecorder circular buffer (~3 min) runs in memory.
4. Big play happens → hit **−10s / −30s / −1m / −3m** or **Replay Buffer**.
5. Jump back to live anytime.

**Note:** `getDisplayMedia` (tab capture) is **not available on iOS Safari**. Use Mode 1 on iPhone.

## Controls
- Play / Pause
- Speed selector
- Relative rewind buttons
- Live Edge
- Keyboard: Space = play/pause, ← / → = ±10s

## Technical notes
- Pure client-side. No server, no telemetry, no external scripts.
- Buffer is kept in RAM only (pruned automatically).
- Memory usage scales with bitrate × buffer length; 3 min of 1080p can be substantial — close the tab when done.
- Works best in desktop Chrome / Edge / Brave. Firefox also supported for capture.

## Part of the TRU family
Sovereign, offline-first tools. No cloud dependency for the player itself.

---
*Praise Jesus. Use it to review the game, not to miss the moment.*
