# ✨ UI Components & Animations

The portfolio combines visual artistry with smooth performance by utilizing top-tier visual primitives from **Aceternity UI**, **Magic UI**, and **React Three Fiber**.

---

## 🎨 Aceternity UI Components (`src/components/ui/`)

### 1. Apple Cards Carousel (`apple-cards-carousel.tsx`)
- A horizontal drag-and-scroll carousel inspired by Apple's product showcase.
- Features smooth snap scrolling, dynamic blur overlays, and full-screen expandable modal drawers.

### 2. Bento Grid (`bento-grid.tsx`)
- Asymmetric grid layout organizing personal bios, GitHub stats, current tech focus, and Spotify playlists into responsive glassmorphic cards.

### 3. Lamp Effect (`lamp.tsx`)
- Atmospheric lighting cone with radial gradient overlays used to illuminate section titles and hero headers.

### 4. Card Spotlight & Glowing Effect (`card-spotlight.tsx`, `glowing-effect.tsx`)
- Mouse-tracking radial gradient glow that follows the cursor across project cards, creating interactive tactile depth.

### 5. Canvas Reveal Effect (`canvas-reveal-effect.tsx`)
- Interactive dot-matrix shader animation rendered on an HTML5 canvas that reveals colors based on mouse proximity.

### 6. Floating Dock (`floating-dock.tsx`)
- macOS-style responsive floating navigation dock with magnification animations on hover.

### 7. Lens & Compare (`lens.tsx`, `compare.tsx`)
- **Lens**: Magnifying glass zoom preview on hover.
- **Compare**: Interactive slider comparing before/after designs or code vs preview.

---

## 🌌 3D & Particle Systems

### React Three Fiber (`@react-three/fiber`) & Three.js
- High-performance WebGL rendering integrated into React's component lifecycle.
- Used in the **My Universe** section to provide interactive depth and 3D visual anchors.

### tsParticles & Meteors (`@tsparticles/react`, `meteors.tsx`)
- Subtle starry particle background meshes and falling meteor streak effects that render efficiently without causing main-thread frame drops.

---

## 🎬 Motion & Micro-Interactions

- Powered by **Motion** (`motion/react` v12, successor to Framer Motion).
- **Page Transitions**: Smooth staggered entrance animations (`staggerChildren`).
- **Interactive Badges & Buttons**: `whileHover={{ scale: 1.05 }}` and `whileTap={{ scale: 0.95 }}`.
- **Text Flip**: Rotating role titles in the hero section via `container-text-flip.tsx`.
