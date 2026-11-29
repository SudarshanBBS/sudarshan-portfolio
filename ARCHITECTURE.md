# Architecture — Sudarshan Sunil Hadmode Portfolio

## 1. Design Goals & Constraints

- **Zero-Build Static Distribution**: Deploy cleanly to both GitHub Pages and Vercel static edge hosting without requiring Node.js build steps, bundlers, or transpilation.
- **Immediate First-Meaningful Content**: Eliminate artificial splash delays so reviewers reach the system case studies immediately on load.
- **Self-Contained Interactive WebGL**: Demonstrate procedural 3D graphics and Canvas 2D texture generation directly in code using Three.js `r169` without shipping external `.glb`/`.gltf` binary meshes.

---

## 2. Technology Choices & Trade-offs

| Decision | Chosen Approach | Rejected Alternative | Trade-off |
| :--- | :--- | :--- | :--- |
| **Application Shell** | Single `index.html` + Browser ESM Import Map | Next.js / Vite React SPA | Zero build pipeline and zero `node_modules` drift, at the cost of no tree-shaking or modular CSS/JS caching. |
| **3D Scene Geometry** | Procedural `RoundedBoxGeometry`, `CylinderGeometry`, `SphereGeometry`, `TorusGeometry` | External `.gltf` model + Draco loader | Avoids large binary mesh fetches and asset-pipeline dependencies, but limits geometric fidelity to primitive composition. |
| **Facial Animation** | Offscreen `HTMLCanvasElement` ($512 \times 384$) mapped to `THREE.CanvasTexture` | Multiple swapped PNG textures | Zero extra network requests and instant expression transitions; requires manual `needsUpdate = true` discipline. |
| **Architecture Diagrams** | Monospace ASCII pipelines in `<pre class="arch-diagram">` | Client-side Mermaid.js runtime | Zero runtime bundle overhead (~400 KB+ saved) and deterministic layout across narrow mobile viewports. |
| **Certificate Storage** | Inline `data:image/jpeg;base64` with `loading="lazy"` | External image files in `assets/` | Guarantees single-file portability, but inflates raw `index.html` to ~1.16 MB and delays document parsing on slow links. |

---

## 3. Runtime Lifecycle & Performance Controls

1. **Viewport Gating (`IntersectionObserver`)**:
   - The Three.js hero loop checks `isHeroVisible` updated at `threshold: 0.05`. Once a reviewer scrolls past the hero to the case studies, `renderer.render(scene, camera)` is skipped completely to preserve battery and CPU/GPU headroom.
2. **Responsive Sizing (`ResizeObserver`)**:
   - Camera aspect ratio, vertical FOV ($46^\circ$ under `600px`, $38^\circ$ desktop), canvas buffer size, and DPR clamp ($\min(\text{DPR}, 2)$) recalculate only on container resize.
3. **Coarse-Pointer Detection**:
   - Devices matching `(hover: none) and (pointer: coarse)` bypass the custom cursor `requestAnimationFrame` tracker to avoid unnecessary layout work on touchscreens.

---

## 4. Directory Layout

```text
sudarshan-portfolio/
├── index.html                    # Complete portfolio shell, CSS, case studies, archive & WebGL script
├── README.md                     # Technical overview, math, benchmarks & failure modes
├── ARCHITECTURE.md               # Design rationale & trade-off analysis
├── llms.txt                      # Machine-readable entity & project manifest
├── robots.txt                    # Crawler directives
├── sitemap.xml                   # Public sitemap
├── googlee30616999c39952b.html   # Search Console verification token
└── assets/
    └── pixel-companion.gif       # Static asset
```
