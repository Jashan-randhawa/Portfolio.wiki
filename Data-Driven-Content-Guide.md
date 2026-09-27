# 📝 Data-Driven Content Guide

All portfolio content, curated music playlists, project mockups, work history, and social links are centralized in `src/data/`. You can customize the entire portfolio without modifying component markup or JSX.

---

## 📁 Data Configuration Files

| File | Purpose | Key Data Fields |
|---|---|---|
| `punjabi-genres.ts` | 100 Curated Punjabi Songs across 5 Genres | Genre ID, name, description, tracks array (id, title, artist, album, streamUrl) |
| `projects.ts` | Portfolio projects showcase | Title, category, 16:10 mockup path, techStack, githubLink, liveLink, description |
| `experience.tsx` | Career & education timeline | Year, role, organization, description, certificate badges |
| `tech-stack.ts` | Categorized skill chips | Category name, skills array, icon identifiers |
| `role-titles.ts` | Flipping hero role titles | Array of strings (e.g. `["Full Stack Developer", "AI Explorer"]`) |
| `my-networks.ts` | Social media & contact links | Platform name, profile URL, icon component |
| `learning-resource.ts` | Recommended learning resources | Resource title, link, category |

---

## 🎵 1. Customizing the Curated Music Library (`src/data/punjabi-genres.ts`)

The music player is pre-loaded with **100 curated Punjabi songs** categorized into 5 genres.

```typescript
export interface JioSaavnSong {
  id: string
  title: string
  artist: string
  album: string
  year?: string
  duration: number
  image: string
  streamUrl: string
}

export interface MoodCategory {
  id: string
  name: string
  description: string
  badge: string
  tracks: JioSaavnSong[]
}

export const PUNJABI_GENRES: MoodCategory[] = [
  {
    id: "bhangra",
    name: "Bhangra / Party",
    description: "High-energy dhol beats, celebratory rhythms, and modern Punjabi party anthems",
    badge: "20 Songs",
    tracks: [
      {
        id: "3hTPwXPr",
        title: "Lover",
        artist: "Diljit Dosanjh",
        album: "MoonChild Era",
        year: "2021",
        duration: 198,
        image: "https://c.saavncdn.com/974/MoonChild-Era-Punjabi-2021-20210822180004-500x500.jpg",
        streamUrl: "https://aac.saavncdn.com/974/d5c4..._160.mp4"
      },
      // ... 19 additional Bhangra songs
    ]
  },
  // ... Motivational, Rap/Hip-Hop, Sufi, and Folk playlists
]
```

### Adding New Songs
1. Retrieve the song ID or metadata via the internal API: `GET /api/music/search?q=Your+Song+Title`.
2. Copy the resulting `JioSaavnSong` object directly into your target genre's `tracks` array.

---

## 💼 2. Adding or Modifying Projects (`src/data/projects.ts`)

Project items feature dedicated `16:10` uncropped mockups and category filters.

```typescript
export const PROJECTS = [
  {
    category: "Portfolio Website",
    title: "Portfolio",
    src: "/images/mockup/portfolio_mockup.png",
    techStack: ["Next.js", "TypeScript", "Tailwind CSS", "Motion"],
    githubLink: "https://github.com/Jashan-randhawa/Portfolio",
    liveLink: "https://jashan2978.vercel.app",
    description:
      "A modern, responsive portfolio website that highlights my journey as a full-stack and AI developer, showcasing projects, skills, and experience with performance and accessibility in mind.",
  },
  {
    category: "Artificial Intelligence",
    title: "AI Fitness Tracker",
    src: "/images/mockup/ai-fitness-tracker_mockup.png",
    techStack: ["React", "Strapi", "Gemini AI", "TypeScript"],
    githubLink: "https://github.com/Jashan-randhawa/AI-FitnessTracker1",
    liveLink: "https://ai-fitness-tracker1.vercel.app",
    description:
      "An AI-powered fitness tracker to log meals, track workouts, chat with FitBot, watch workout videos, monitor weather, and stay updated with health news.",
  },
  // ... Additional projects
]
```

> [!TIP]
> Ensure all mockup screenshots in `/public/images/mockup/` are saved in a clean `16:10` aspect ratio (e.g. `1920x1200` or `1440x900`) for pixel-perfect presentation inside the carousel viewports.

---

## 📅 3. Updating Career & Education Timeline (`src/data/experience.tsx`)

Add or update academic and professional milestones:

```typescript
export const EXPERIENCES = [
  {
    year: "2022 - 2026",
    role: "B.Tech in Information Technology",
    company: "JMIT Radaur, Haryana",
    description:
      "Comprehensive education in Data Structures & Algorithms, Object-Oriented Programming, Database Management Systems, and Web Engineering.",
    skills: ["Data Structures", "Algorithms", "C++", "Full-Stack Web"],
  },
  // ... other career entries
]
```

---

## 🌐 4. Updating Social Networks (`src/data/my-networks.ts`)

```typescript
export const NETWORKS = [
  { name: "GitHub", url: "https://github.com/Jashan-randhawa" },
  { name: "LinkedIn", url: "https://linkedin.com/in/jashan-randhawa" },
  { name: "Twitter / X", url: "https://twitter.com" },
  { name: "Email", url: "mailto:jashanpreet@example.com" },
]
```
