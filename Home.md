# 🚀 Jashanpreet Singh — Portfolio Wiki

Welcome to the technical documentation and developer wiki for **Jashanpreet Singh's Developer Portfolio** (Repository: [Jashan-randhawa/Portfolio](https://github.com/Jashan-randhawa/Portfolio) • Live Site: [jashan2978.vercel.app](https://jashan2978.vercel.app)).

This portfolio is an interactive showcase engineered with **Next.js 15/16 (App Router)**, **React 19**, **TypeScript 5**, **Tailwind CSS v4**, **Three.js / React Three Fiber**, **Framer Motion**, and advanced UI primitives from **Aceternity UI**, **Magic UI**, and **shadcn/ui**.

---

## 🧭 Wiki Directory

| Section | Focus Area | Description |
|---|---|---|
| 🚀 **[[Getting Started]]** | Setup | Prerequisites, local installation with Turbopack, scripts, and build instructions |
| 🏗️ **[[Architecture & Design System]]** | Architecture | Next.js App Router, Tailwind CSS v4, dark/light theming, and directory layout |
| ✨ **[[UI Components & Animations]]** | Visuals | Aceternity UI, Magic UI, Three.js 3D canvas, particles, and motion transitions |
| 📝 **[[Data-Driven Content Guide]]** | Content | How to customize projects, experience, skills, networks, and role titles via `src/data/` |
| 📱 **[[Features & Sections]]** | UX / Sections | Hero, Bento Grid About Me, Interactive Timeline, Spotify Embed, and Project Showcase |
| 🌐 **[[Deployment & Optimization]]** | DevOps | Vercel CI/CD, Next.js image optimization, speed insights, analytics, and SEO |

---

## ⚡ Architectural Overview

```mermaid
graph TD
    Client["Next.js 15/16 App Router (React 19 + TypeScript)"]
    Theme["next-themes (System / Dark / Light)"]
    Styles["Tailwind CSS v4 + tw-animate-css"]
    MotionEngine["Framer Motion 12 + Three.js Canvas"]
    DataLayer["Static Data Configs (src/data/)"]

    Client --> Theme
    Client --> Styles
    Client --> MotionEngine
    Client --> DataLayer

    subgraph UI_Primitives["Component Primitives"]
        Aceternity["Aceternity UI (Lamp, Bento Grid, Apple Cards, Spotlight)"]
        MagicUI["Magic UI (Sparkles, Meteors, Glow Effects)"]
        Radix["Radix UI Primitives (Dialog, Dropdown, Slot, Vaul)"]
    end

    Client --> UI_Primitives
```

---

## 🌟 Key Portfolio Highlights

- **🌗 Fluid Light / Dark Theming**: Built-in system preference detection, smooth color transitions, and theme-adaptive components powered by `next-themes`.
- **🎨 Interactive 3D & Particle Canvases**: Dynamic visual depth powered by Three.js, React Three Fiber (`@react-three/fiber`), and tsParticles engine.
- **💼 Premium Component Primitives**: Featuring Aceternity UI's Apple Cards Carousel, Canvas Reveal Effect, Card Spotlight, Floating Dock, Glowing Effects, Lamp header, and Bento Grid layout.
- **📦 100% Data-Driven Architecture**: Easily update projects, career timeline, tech stack, and personal interests by modifying clean TypeScript files in `src/data/` without touching JSX layouts.
- **⚡ Peak Performance**: Engineered with Next.js Turbopack, automated image optimization, responsive layout containers, and Vercel Analytics / Speed Insights.
