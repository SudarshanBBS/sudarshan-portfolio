# Sudarshan Sunil Hadmode — Engineering Portfolio

A zero-build, single-page developer portfolio presenting system architecture case studies for **Alumni AI**, **AgentForge**, and **Newton's Apple**, backed by a live Three.js (`r169`) WebGL scene and a 2D particle canvas. The entire client runtime ships as static HTML, CSS, and browser-native ES modules using an Import Map without a bundler or server-side runtime.

---

## System Architecture

```mermaid
flowchart LR
    A[Browser DOM + CSS Variables] --> B[bg-canvas 2D Particle Graph]
    A --> C[Three.js r169 WebGL Engine]
    C --> D[Offscreen 512x384 CanvasTexture]
    A --> E[IntersectionObserver]
    E -- "off-viewport: halt draw" --> C
    A --> F[ResizeObserver + DPR Clamp]
    F --> C
    G[cdn.jsdelivr.net / three@0.169.0] -. "ESM Import Map" .-> C
```

---

## Algorithmic & Rendering Details

1. **Damped Pointer Kinematics (`index.html`)**:
   - Pointer coordinates $(x_p, y_p)$ are normalized around the hero focal anchor and clamped to $[-1, 1]$.
   - Orientation converges smoothly via first-order exponential damping per animation frame:
     $$\theta_{t+1} = \theta_t + \alpha(\theta_{\text{target}} - \theta_t), \quad \alpha = 0.08$$
2. **Offscreen Procedural Texture Synthesis**:
   - Rather than loading external video or sprite sheets, a $512 \times 384$ offscreen `<canvas>` synthesizes scanlines, blinks, and state-driven facial geometry (`idle`, `happy`, `wink`, `thinking`, `sparkle`), uploading updates to GPU via `faceTexture.needsUpdate = true` only on expression/blink transitions.
3. **2D Proximity Particle Graph (`bg-canvas`)**:
   - $N$ particles ($N = 80$ desktop, $N = 35$ mobile) integrate linear drift and connect pairs within Euclidean distance $d < d_{\max}$ ($90\text{ px}$ desktop, $70\text{ px}$ mobile) with alpha attenuation $0.08 \cdot (1 - d / d_{\max})$.
4. **GPU Budget Controls**:
   - Pixel ratio is clamped to $\min(\text{window.devicePixelRatio}, 2)$ and the WebGL `requestAnimationFrame` loop short-circuits whenever `#hero` leaves the viewport (`IntersectionObserver`, threshold `0.05`).

---

## Benchmarks

| Metric | Value | Notes |
| :--- | :--- | :--- |
| Document Size (`index.html`) | `~1.16 MB` (`555.8 KB` gzipped over wire) | Includes 6 inline base64 JPEG certificates in `#archive` |
| External Asset Transfer | `207.1 KB` (`three.module.js` + `RoundedBoxGeometry.js`) | Measured via Chromium resource timing (`0` failed requests) |
| First Contentful Paint (FCP) | `2,276 ms` | Measured in headless Chromium (`1280x800`, `TTFB: 176 ms`) |
| Largest Contentful Paint (LCP) | `2,296 ms` (`CLS: 0`) | Measured in headless Chromium on `sudarshan-portfolio-navy.vercel.app` |
| Sustained WebGL Hero Frame Rate | `60.0 FPS` (`16.67 ms` mean, `16.70 ms` p95) | Measured across 120 `requestAnimationFrame` samples |

---

## Known Limitations & Failure Modes

1. **Large Monolithic HTML Payload (~1.16 MB)**: Six certificate images in the secondary `#archive` section are embedded as inline `data:image/jpeg;base64` strings inside `index.html`, preventing independent browser HTTP caching and increasing initial HTML download size.
2. **External CDN Dependency for WebGL**: `three@0.169.0` and `RoundedBoxGeometry` are imported from `https://cdn.jsdelivr.net/...`. In offline or strict firewall environments blocking `cdn.jsdelivr.net`, the 3D hero scene will not initialize while the static HTML/CSS and 2D `<canvas>` continue to function.
3. **$O(N^2)$ Particle Distance Checks**: The background particle graph checks pairwise Euclidean distances across all $N$ particles each frame ($3,160$ pair checks/frame on desktop at $N=80$); while bounded for small $N$, scaling $N$ without spatial hashing would degrade CPU frame time.
4. **No Automated Browser/Accessibility CI**: Layout and visual regressions are verified manually rather than via automated Playwright or Lighthouse CI checks in this repository.

---

## Local Setup (Under 3 Commands)

```bash
git clone https://github.com/SudarshanBBS/sudarshan-portfolio.git
cd sudarshan-portfolio
python -m http.server 8000
```

Open `http://localhost:8000`.

---

## Credits

Maintained by **Sudarshan Sunil Hadmode** (Pune, India) · Team Alum (**Sudarshan & Soham**). See [ARCHITECTURE.md](ARCHITECTURE.md) for internal design trade-offs.
