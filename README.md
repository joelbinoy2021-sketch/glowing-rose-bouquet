# 🌹 Glowing 3D Rose Bouquet

> *"Every point is maths."*

An interactive 3D point-cloud bouquet of glowing roses built with **Three.js** and **WebGL**. Rendered from **166,000+ mathematical points** using parametric surfaces, custom additive-glow GLSL shaders, and post-processing bloom.

---

## ✨ Features

- **13 Parametric 3D Roses** — Layered, scalloped rose petals (`3.6` staggered petals per turn) with curled tips and highlighted petal rims, arranged in a domed bouquet.
- **Pleated Wrapping Paper & Bow** — Parametric cone with 16 vertical folds, a dipped front lip, and a figure-8 ribbon bow with wavy tails.
- **Fairy Lights & Halo Sparkles** — Spiraling golden fairy-light strand and drifting ambient sparkles.
- **Interactive Controls**:
  - **OrbitControls**: Drag to rotate, scroll to zoom, right-drag to pan.
  - **Glow / Bloom Slider**: Adjust `UnrealBloomPass` intensity in real time.
  - **Light Size Slider**: Scale particle size dynamically.
  - **Camera Presets**: Switch between **Front**, **Top-Down**, and **Close-Up** views.
  - **Color Palettes**: **Rose**, **Crimson**, and **Lavender** themes.
  - **Toggles**: Auto-Rotate and ambient Sparkles.

---

## 🚀 Live Demo

Add your hosted URL here:
- **Live Site**: `https://<your-username>.github.io/glowing-rose-bouquet/`

---

## 🛠️ Run Locally

Because the app uses ES modules (`<script type="importmap">`), serve it with any local HTTP server:

```bash
git clone https://github.com/<your-username>/glowing-rose-bouquet.git
cd glowing-rose-bouquet
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

---

## 📐 How the Math Works

Every element in the scene is generated purely from parametric equations in JavaScript:

- **Roses**: Each bloom uses a spiral angle $\theta \in [0, 15.5\pi]$, a progressive opening angle $p$, and a scalloped petal notch function `petalCut` combined with a cupped S-curve profile.
- **Wrapping Paper**: A radius function $r(h, c)$ with `clip(h)` flares and `cos(16 * c)` pleats, shaped at the top by an exponential `lip` curve.
- **Bow & Ribbons**: A figure-8 curve (`sin(t)`, `sin(2t)`) paired with symmetric sine-wave ribbon tails.
- **Fairy Lights**: A 3D golden spiral `R = 1.18 + 0.42 * sin(5t + 0.4)` wrapping the bouquet.

---

## 🧰 Tech Stack

- [Three.js](https://threejs.org/) (`OrbitControls`, `EffectComposer`, `UnrealBloomPass`)
- Custom GLSL Vertex & Fragment Shaders (`THREE.AdditiveBlending`)
- Vanilla HTML5 / CSS3 / JavaScript (zero build step)

---

## 📄 License

MIT
