# 🏗️ Architecture & Design System

The portfolio leverages a modern frontend architecture centered on **Next.js App Router**, **React 19**, and **Tailwind CSS v4**.

---

## 💻 Core Technology Stack

- **Framework**: Next.js 15/16 App Router (`src/app/`)
- **Language**: TypeScript 5.x (`strict: true`)
- **Design System**: Tailwind CSS v4 using modern PostCSS integration
- **Theme Engine**: `next-themes` with class-based toggling
- **Component Primitives**: Radix UI (`@radix-ui/react-*`), Vaul (mobile drawers)
- **Icons**: Lucide React + Tabler Icons React (`@tabler/icons-react`)
- **Animation Engine**: Motion (`motion/react` v12) + Three.js / React Three Fiber

---

## 📂 Project Structure

```
Portfolio/
├── public/                      # Static assets (images, badges, resume PDF, favicons)
├── src/
│   ├── app/                     # Next.js App Router
│   │   ├── layout.tsx           # Root HTML layout, ThemeProvider, fonts
│   │   ├── page.tsx             # Home landing page aggregating all containers
│   │   └── globals.css          # Global CSS & Tailwind v4 theme directives
│   ├── components/              # Modular UI components
│   │   ├── ui/                  # Reusable primitives (Lamp, Bento Grid, Carousel, Cards)
│   │   └── magicui/             # MagicUI animated elements (Sparkles, Meteors)
│   ├── containers/              # Page Section Views
│   │   ├── about-me/            # Bento grid personal summary, education, Spotify
│   │   ├── my-universe/         # Interactive 3D / canvas / projects visual section
│   │   ├── personal-interests/  # Interests, hobbies, and learning resources
│   │   └── my-resume.tsx        # Career resume preview and download modal
│   ├── data/                    # Pure TypeScript Content Configuration
│   │   ├── projects.ts          # Featured projects, stack tags, live links, repo URLs
│   │   ├── experience.tsx       # Career timeline entries, milestones, certificates
│   │   ├── tech-stack.ts        # Skills categorization (Frontend, Backend, AI, Tools)
│   │   ├── role-titles.ts       # Animated flipping role titles (Full Stack, AI Dev)
│   │   ├── my-networks.ts       # Social links (GitHub, LinkedIn, Email, Twitter)
│   │   └── learning-resource.ts # Articles, books, and courses curated
│   ├── hooks/                   # Custom React hooks
│   ├── lib/                     # Utilities (`cn` class merger with clsx & tailwind-merge)
│   ├── styles/                  # Supplemental styles
│   └── types/                   # TypeScript interfaces and type definitions
├── components.json              # shadcn UI component configuration
├── next.config.ts               # Next.js configuration (images, experimental features)
└── tsconfig.json                # TypeScript path aliases (`@/*` -> `./src/*`)
```

---

## 🎨 Theme System (`next-themes`)

The application supports seamless **Dark** and **Light** modes:
- **Provider Setup**: `ThemeProvider` in `src/app/layout.tsx` wraps the application tree with `attribute="class"` and `defaultTheme="system"`.
- **CSS Variables**: Color tokens (background, foreground, border, card, primary) are declared as CSS variables in `src/app/globals.css` and mapped in Tailwind CSS v4.
- **Contrast & Legibility**: Components dynamically adapt backgrounds, glassmorphic blurs (`backdrop-blur-md`), and border gradients depending on the active theme.
