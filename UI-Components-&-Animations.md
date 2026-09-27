# ✨ UI Components & Animations

The portfolio combines visual artistry with smooth performance by utilizing top-tier visual primitives from **Aceternity UI**, **Magic UI**, **Radix UI**, and **React Three Fiber**.

---

## 🎨 1. Apple Cards Carousel & Projects Showcase (`src/components/ui/apple-cards-carousel.tsx`)

### 16:10 Uncropped Mockup Viewports
- Dedicated `aspect-[16/10]` viewport frames preserve the full clarity of UI mockups without awkward image clipping.
- Glassmorphic card styling with glowing accents (`bg-neutral-950/60 p-2 sm:p-3 rounded-2xl`).

### 5-Second Circular Auto-Slide Engine
- Advances smoothly every 5000ms using a high-precision 50ms tick interval timer.
- **Infinite Circular Navigation**: Automatically wraps around from the final card back to the initial card smoothly.
- **Smart Pause**: Automatically suspends auto-sliding when:
  - The user hovers over the carousel track.
  - A project detail modal dialog is currently open.
  - The browser tab is inactive (`document.hidden`).

### Interactive Modal Dialogs
- Powered by `motion/react` and Radix UI dialog primitives.
- Features smooth entry/exit spring physics, comprehensive project descriptions, tech stack pills, and direct CTA buttons for live demos and GitHub repositories.

---

## 🎵 2. Spotify-Inspired Music Lounge Components (`src/containers/personal-interests/music-player/`)

### 360° Spinning Vinyl Record Disc
- Replicates an authentic vinyl record slipping out of its album sleeve.
- Continuous 360° CSS rotation keyframe synchronized with audio playback.
- Automatically and smoothly transitions back into its jacket or pauses when playback is paused.

### Real-Time Bouncing Equalizer Waveform
- Multi-bar animated waveform visualizer reflecting live playback status.
- Keyframed vertical frequency bounces give tactile audio feedback.

### 5-Second Circular Chip Auto-Sliders
- Interactive chips for genres (*Bhangra*, *Motivational*, *Rap/Hip-Hop*, *Sufi*, *Folk*), artist presets (*Diljit Dosanjh*, *Karan Aujla*, *Sidhu Moose Wala*, etc.), and quick-picks.
- Infinite circular sliding that loops smoothly every 5 seconds without abrupt jump cuts.
- Cleared of clutter with hidden badges for a sleek minimal aesthetic.

### Complete Audio Playback Controls
- Seekable scrub progress bar with live current time and total duration timestamps.
- Volume slider with one-tap mute/unmute toggle.
- Repeat toggles: *Off*, *Repeat Playlist*, and *Repeat Single Track*.
- Interactive heart button for saving favorites.

---

## 🌌 3. 3D & Particle Systems

### React Three Fiber (`@react-three/fiber`) & Three.js
- High-performance WebGL rendering integrated into React's component lifecycle.
- Used in the **My Universe** section (`src/containers/my-universe/`) to render interactive 3D particle spheres and depth anchors.

### tsParticles Engine (`@tsparticles/react`, `@tsparticles/slim`)
- Lightweight particle canvas creating starry depth and ambient floating particles without consuming CPU cycles or causing main-thread frame drops.

---

## 🪄 4. Aceternity UI & Magic UI Primitives

### Lamp Effect (`lamp.tsx`)
- Atmospheric lighting cone with radial gradient overlays used to illuminate section titles and hero headers.

### Floating Dock (`floating-dock.tsx`)
- macOS-style responsive floating dock with magnification animations on hover.

### Container Text Flip (`container-text-flip.tsx`)
- Dynamic flipping text transitioning smoothly through developer roles (*Full Stack Developer*, *AI Engineer*, *Problem Solver*).

### Bento Grid (`bento-grid.tsx`)
- Asymmetric grid layout organizing personal bios, GitHub stats, tech stacks, and music lounge into responsive glassmorphic cards.

---

## 🎬 5. Motion & Micro-Interactions

- Powered by **Motion** (`motion/react` v12, Framer Motion v12).
- **Spring Physics**: Physics-based natural dampening on card clicks and modal dialog expands.
- **Cross-Browser Scrollbar Standard**: Custom `.no-scrollbar` rules eliminate intrusive scrollbars across Chrome, Safari, Firefox, and Edge.
