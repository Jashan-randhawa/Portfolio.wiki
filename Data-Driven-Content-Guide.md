# 📝 Data-Driven Content Guide

All personal information, projects, work history, and social links are centralized in `src/data/`. You can customize the entire portfolio without modifying component markup.

---

## 📁 Data Configuration Files

| File | Purpose | Key Fields |
|---|---|---|
| `projects.ts` | Portfolio projects showcase | Title, description, tech stack, image, live demo, repo URL |
| `experience.tsx` | Career & education timeline | Year, role, organization, description, certificate badges |
| `tech-stack.ts` | Categorized skill chips | Category name, skills array, icon identifiers |
| `role-titles.ts` | Flipping hero role titles | Array of strings (e.g. `["Full Stack Developer", "AI Engineer"]`) |
| `my-networks.ts` | Social media & contact links | Platform name, profile URL, icon component |
| `learning-resource.ts` | Recommended resources | Resource title, link, category |

---

## 💼 1. Adding a New Project (`src/data/projects.ts`)

Add a new object to the `PROJECTS` array:

```typescript
export const PROJECTS = [
  {
    title: "FitTrack AI",
    description: "Intelligent health, nutrition, and fitness operating system with multimodal AI vision food logging.",
    techStack: ["React 19", "TypeScript", "Tailwind CSS", "Node.js", "MongoDB", "OpenRouter"],
    image: "/images/projects/fittrack.png",
    liveUrl: "https://ai-fitness-tracker1.vercel.app",
    githubUrl: "https://github.com/Jashan-randhawa/AI-FitnessTracker1",
    featured: true,
  },
  // ... other projects
];
```

---

## 📅 2. Updating Experience (`src/data/experience.tsx`)

To add internships, jobs, or education milestones:

```typescript
export const EXPERIENCES = [
  {
    year: "2025 - Present",
    role: "AI Developer",
    company: "Digital Fortress",
    description: "Designing autonomous AI agents, multi-channel webhook integrations, and RAG pipelines.",
    skills: ["AI Agents", "Python", "FastAPI", "Next.js"],
    badge: "Active",
  },
  {
    year: "2022 - 2026",
    role: "B.Tech in Information Technology",
    company: "JMIT Radaur, Haryana",
    description: "Core coursework in Data Structures, Algorithms, Database Systems, and Web Engineering.",
    skills: ["DSA", "Full Stack", "Software Engineering"],
  }
];
```

---

## 🌐 3. Updating Social Links (`src/data/my-networks.ts`)

```typescript
export const NETWORKS = [
  { name: "GitHub", url: "https://github.com/Jashan-randhawa" },
  { name: "LinkedIn", url: "https://linkedin.com/in/jashan-randhawa" },
  { name: "Twitter / X", url: "https://twitter.com" },
  { name: "Email", url: "mailto:jashanpreet@example.com" }
];
```
