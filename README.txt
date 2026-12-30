# Mountain & Jungle Off-Road Racing (NFS-inspired)

Single-file web app: `index.html` (Three.js ES module + Web Audio API, no build step).

## Run
Some browsers restrict ES modules / audio when opened as `file://`. Use a local static server:

**Python (recommended)**
```bash
cd /path/to/GAME
python -m http.server 8080
# open http://localhost:8080
```

**Node**
```bash
npx serve .
```

Then open the served URL. Click "Start Race" to enter the garage (audio requires a user gesture).

## Controls
- W / Up: Throttle
- S / Down: Brake / Reverse
- A,D / Left,Right: Steer
- Space: Handbrake / Drift
- Shift: NOS boost
- C: Cycle camera (Chase / Hood / Cinematic)
- L: Toggle headlights
- R: Reset / respawn on road
