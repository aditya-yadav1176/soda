# Diet Soda — Pure Zero Refreshment 🥤✨

An interactive, high-performance 3D beverage landing page built as a **single self-contained HTML/CSS/JS file** with zero build steps, bundlers, or frameworks. 

Featuring real-time cursor tilt tracking, choreographed 3D texture swapping, particle physics force-fields, and dynamic background morphing.

---

## 🌟 Key Features

- **Real-Time 3D Product Tracking**: A central 3D soda can rendered with Google's `<model-viewer>` that dynamically tilts and tracks the user's cursor in real time.
- **Choreographed Flavor Transitions**: 
  - Switch between **Diet Classic** (Teal Theme) and **Zero Lime** (Blue Theme).
  - Clicking a flavor card or cycling via the navigation arrows triggers a 720° can spin with motion blur and texture swapping at the peak of rotation.
  - Floating berry models implode toward the center, swap models (**Cherry ↔ Blueberry**), and explode out to new random positions.
- **Interactive Force-Field Physics**: Dozens of floating 3D berry models feature pointer repulsion physics—pushing away dynamically as the cursor approaches while bobbing with organic float animations.
- **Parallax Depth & Ambient Effects**: Multi-layered background leaves and berries move with parallax depth against a dynamic radial gradient background, complemented by continuous rising bubbles.
- **Continuous Cycle Carousel**: Interactive previous (`←`) and next (`→`) arrow controls endlessly cycle between flavors.
- **Optimized for Static Hosting**: Preconnected CDNs, resource preloading, eager/lazy asset loading prioritization, and a sleek glassmorphic loading spinner ensure instant reveals on GitHub Pages.

---

## 🛠 Tech Stack

- **HTML5 & Vanilla CSS3**: Custom glassmorphism UI, responsive layout, CSS variables, and keyframe animations.
- **Vanilla JavaScript (ES6+)**: Custom physics, lerp smoothing, event orchestration, and modular arithmetic navigation.
- **GSAP (GreenSock Animation Platform)**: High-performance timelines, CSS variable tweening, and motion blur choreography.
- **Google `<model-viewer>`**: Native Web Components for GPU-accelerated 3D GLB model rendering and PBR texture manipulation.

---

## 🚀 Getting Started

Since this project has **zero dependencies or build steps**, running it is instant:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/aditya-yadav1176/soda.git
   cd soda
   ```
2. **Open in Browser**:
   - Double-click `index.html` to open it directly in any modern web browser.
   - Or serve it using any simple local server (e.g., VS Code Live Server, `python -m http.server`, or `npx serve`).

---

## 🌐 GitHub Pages Deployment

This project is 100% optimized for [GitHub Pages](https://pages.github.com/):
1. Go to your GitHub Repository **Settings** > **Pages**.
2. Select **Deploy from a branch** and choose the `main` branch / `root` folder.
3. Your 3D landing page will be live in seconds!

---

## 🎨 Design & Palette

- **Classic Teal Theme**: `#0b8a78` → `#044e3b` → `#011411`
- **Zero Lime Blue Theme**: `#0b4f8a` → `#04294e` → `#010c14`
- **Signature Pink Accent**: `#fbcfe8`
- **Typography**: Google Fonts (`Galada` for cursive headings, `Inter` for body, `Manrope` for navigation badges, `Outfit`).
