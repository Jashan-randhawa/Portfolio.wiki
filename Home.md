# 🚀 Jashanpreet Singh — Portfolio Wiki

Welcome to the technical documentation and developer wiki for **Jashanpreet Singh's Developer Portfolio** (Repository: [Jashan-randhawa/Portfolio](https://github.com/Jashan-randhawa/Portfolio) • Live Site: [jashan2978.vercel.app](https://jashan2978.vercel.app)).

This portfolio is an interactive showcase engineered with **Next.js 16 (App Router)**, **React 19**, **TypeScript 5**, **Tailwind CSS v4**, **Three.js / React Three Fiber**, **Motion (Framer Motion v12)**, **Node-Forge (DES-ECB Crypto)**, and advanced UI primitives from **Aceternity UI**, **Magic UI**, and **Radix UI**.

---

## 🧭 Wiki Directory

| Section | Focus Area | Description |
|---|---|---|
| 🚀 **[[Getting Started]]** | Setup | Prerequisites, local installation, Yarn/npm scripts, and Turbopack/Webpack build workflow |
| 🏗️ **[[Architecture & Design System]]** | Architecture | Next.js 16 App Router, Tailwind CSS v4, dark/light theming, DES-ECB crypto engine, and directory layout |
| ✨ **[[UI Components & Animations]]** | Visuals | Apple Carousel, 16:10 mockup frames, spinning vinyl player, live equalizer, 5s circular sliders, and Three.js |
| 📝 **[[Data-Driven Content Guide]]** | Content | How to customize 100 Punjabi songs, projects, experience, skills, networks, and role titles via `src/data/` |
| 📱 **[[Features & Sections]]** | UX / Sections | Apple Projects Showcase, Spotify Music Lounge with JioSaavn streaming, Bento Grid, 3D Universe, and Resume |
| 🌐 **[[Deployment & Optimization]]** | DevOps | Vercel CI/CD, Webpack production builds, Next.js image optimization, speed insights, analytics, and SEO |

---

## ⚡ Architectural Overview

```mermaid
graph TD
    Client["Next.js 16 App Router (React 19 + TypeScript 5)"]
    Theme["next-themes (System / Dark / Light)"]
    Styles["Tailwind CSS v4 + @tailwindcss/postcss"]
    MotionEngine["Motion (Framer Motion v12) + Three.js Canvas"]
    CryptoEngine["Node-Forge (DES-ECB Decryption for JioSaavn Audio)"]
    DataLayer["Static & Curated Data (src/data/ - 100 Songs, Projects, Timeline)"]

    Client --> Theme
    Client --> Styles
    Client --> MotionEngine
    Client --> CryptoEngine
    Client --> DataLayer

    subgraph Audio_Subsystem["Music Engine"]
        JioSaavnAPI["JioSaavn Gateway (Search & Song APIs)"]
        StreamDecryption["DES-ECB Media URL Decryption (Key: 38346591)"]
        VinylPlayer["Spinning Vinyl Disc + Live Waveform Equalizer"]
        CircularChips["5s Circular Auto-Sliding Chips & Presets"]
        JioSaavnAPI --> StreamDecryption --> VinylPlayer
        CircularChips --> VinylPlayer
    end

    subgraph UI_Primitives["Component Primitives"]
        AppleCarousel["Apple Cards Carousel (16:10 Uncropped Mockups + 5s Auto-Slide)"]
        Aceternity["Aceternity UI (Lamp, Bento Grid, Spotlight, Floating Dock)"]
        ThreeCanvas["Three.js & React Three Fiber (Interactive 3D Canvas)"]
        Radix["Radix UI Primitives (Dialog, Dropdown, Slot, Vaul)"]
    end

    Client --> Audio_Subsystem
    Client --> UI_Primitives
```

---

## 🌟 Key Portfolio Highlights

- **🎵 Custom Spotify-Inspired Punjabi Music Lounge**: Direct JioSaavn API integration with real-time DES-ECB media decryption, 100 curated tracks across 5 Punjabi genres (*Bhangra*, *Motivational*, *Rap/Hip-Hop*, *Sufi*, *Folk*), 360° spinning vinyl record disc, live bouncing audio equalizer waveform, and 5-second circular auto-sliding chips.
- **💻 Apple-Inspired Projects Showcase**: Dedicated 16:10 aspect ratio mockup viewports (`aspect-[16/10]`) with zero distortion or awkward image cropping, 5-second infinite circular auto-slide carousel, dual view toggle (*Carousel* vs *Responsive Grid*), category filters, and interactive modal dialogs.
- **🌗 Fluid Light / Dark Theming**: Built-in system preference detection, smooth color transitions, and theme-adaptive components powered by `next-themes`.
- **🎨 Interactive 3D & Particle Canvases**: Dynamic visual depth powered by Three.js, React Three Fiber (`@react-three/fiber`), and tsParticles engine.
- **📦 100% Data-Driven Architecture**: Easily update projects, 100 Punjabi songs, career timeline, tech stack, and personal interests by modifying clean TypeScript files in `src/data/` without touching JSX layouts.
- **⚡ Next-Gen Engineering**: Next.js 16 with Turbopack for lightning-fast local development and Webpack compiler for rock-solid production deployment on Vercel.
