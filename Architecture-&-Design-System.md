# 🏗️ Architecture & Design System

The portfolio leverages a high-performance frontend architecture centered on **Next.js 16 App Router**, **React 19**, **Tailwind CSS v4**, **Node-Forge (DES-ECB Cryptography)**, and **Motion / React**.

---

## 💻 Core Technology Stack

- **Framework**: Next.js 16.3.6 App Router (`src/app/`)
- **Runtime & UI**: React 19.0.0 (Concurrent features, Server Components, client hooks)
- **Language**: TypeScript 5.x (`strict: true`)
- **Styling**: Tailwind CSS v4 via `@import "tailwindcss"` and modern `@tailwindcss/postcss`
- **Theme Engine**: `next-themes` with HTML class-based switching (`system`, `dark`, `light`)
- **Animation Engine**: Motion (`motion/react` v12) + Three.js / React Three Fiber (`@react-three/fiber`)
- **Cryptography Engine**: Node-Forge (`node-forge` v1.4) for DES-ECB cipher decryption of media streams
- **Component Primitives**: Radix UI (`@radix-ui/react-dialog`, `@radix-ui/react-dropdown-menu`, `@radix-ui/react-slot`), Vaul
- **Icons**: Lucide React (`lucide-react`) + Tabler Icons (`@tabler/icons-react`)
- **Telemetry & Hosting**: Vercel Edge Hosting with `@vercel/analytics` and `@vercel/speed-insights`

---

## 📂 Project Structure

```text
Portfolio/
├── public/                      # Static assets (mockups, resume PDF, favicons)
│   ├── images/
│   │   ├── mockup/              # 16:10 aspect ratio uncropped project screenshots
│   │   └── ...                  # Badges, avatars, and media
│   └── resume.pdf               # Downloadable developer resume
├── src/
│   ├── app/                     # Next.js 16 App Router
│   │   ├── api/                 # Server-side Route Handlers
│   │   │   └── music/
│   │   │       ├── search/      # JioSaavn live search route handler
│   │   │       └── song/        # JioSaavn song metadata & stream URL handler
│   │   ├── about/               # In-depth about page
│   │   ├── experience/          # Career milestones and education
│   │   ├── projects/            # Projects showcase & category filters
│   │   ├── sponsors/            # Open source contributions & sponsorships
│   │   ├── layout.tsx           # Root HTML layout, ThemeProvider, floating dock
│   │   ├── page.tsx             # Landing page aggregating Bento Grid & 3D elements
│   │   └── globals.css          # Tailwind CSS v4 directives & keyframe animations
│   ├── components/              # Modular UI components
│   │   ├── ui/                  # Apple Carousel, Lamp, Bento Grid, Floating Dock
│   │   └── magicui/             # Sparkles, Meteors, Lens, Compare
│   ├── containers/              # Page Section Containers
│   │   ├── about-me/            # Personal summary, story, and highlights
│   │   ├── my-universe/         # Interactive 3D Three.js canvas
│   │   ├── personal-interests/  # Bento grid: Music player, Resume, Tech stack cloud
│   │   │   ├── music-player/    # Spotify-style player, spinning vinyl, circular slider
│   │   │   ├── resume.tsx       # Resume preview card and direct download
│   │   │   └── stack-cloud.tsx  # 3D interactive tech stack cloud
│   │   └── my-resume.tsx        # Career resume preview modal
│   ├── data/                    # Centralized Data Configurations
│   │   ├── projects.ts          # Featured projects metadata, 16:10 mockups, links
│   │   ├── punjabi-genres.ts    # 100 curated Punjabi tracks across 5 mood genres
│   │   ├── experience.tsx       # Career timeline entries, milestones, certificates
│   │   ├── tech-stack.ts        # Skills categorization (Frontend, Backend, AI, Tools)
│   │   ├── role-titles.ts       # Animated flipping role titles (Full Stack, AI Dev)
│   │   ├── my-networks.ts       # Social links (GitHub, LinkedIn, Email, Twitter)
│   │   └── learning-resource.ts # Curated articles, documentation, and guides
│   ├── hooks/                   # Custom hooks (e.g. useOutsideClick)
│   ├── lib/                     # Utilities and API clients
│   │   ├── jiosaavn.ts          # DES-ECB media decryption & JioSaavn API client
│   │   └── utils.ts             # cn class merger with clsx & tailwind-merge
│   ├── styles/                  # Supplemental styles
│   └── types/                   # TypeScript interfaces and global declarations
├── package.json                 # Scripts: "dev": "next dev --turbopack", "build": "next build --webpack"
├── tsconfig.json                # TypeScript path aliases (@/* -> ./src/*)
└── next.config.ts               # Next.js configuration
```

---

## 🔐 Audio Streaming & Decryption Architecture

```mermaid
sequenceDiagram
    participant User as Browser Client
    participant API as Next.js API Route (/api/music/*)
    participant Jio as JioSaavn CDN Gateway
    participant Forge as Node-Forge (DES-ECB)
    participant Audio as HTML5 Audio Element

    User->>API: Request search or song query
    API->>Jio: Query JioSaavn API (__call=search.getResults)
    Jio-->>API: Returns song metadata with encrypted_media_url
    API->>Forge: Decrypt DES-ECB (Key: 38346591, IV: 00000000)
    Forge-->>API: Decrypted direct stream URL (160kbps AAC)
    API-->>User: Returns mapped JioSaavnSong object
    User->>Audio: Mount decrypted URL to <audio src="..." />
    Audio-->>User: Instantaneous CD-quality audio playback
```

---

## 🎨 Theme System (`next-themes`) & Styling

The application supports seamless **Dark** and **Light** modes:
- **Provider Setup**: `ThemeProvider` in `src/app/layout.tsx` wraps the application tree with `attribute="class"` and `defaultTheme="system"`.
- **CSS Variables**: Color tokens (background, foreground, border, card, primary) are declared as CSS variables in `src/styles/globals.css` and mapped in Tailwind CSS v4.
- **Cross-Browser Scrollbar Standard**: Custom `.no-scrollbar` utility classes remove intrusive scrollbars across Chrome, Safari, Firefox, and Edge while retaining smooth native scroll behavior.
- **Build Pipeline**: Development utilizes Turbopack (`next dev --turbopack`) for fast compilation, while production builds utilize Webpack (`next build --webpack`) for optimal Vercel deployment stability.
