# 📱 Features & Sections Walkthrough

A comprehensive walkthrough of every major interactive section in Jashanpreet Singh's developer portfolio.

---

## 🎵 1. Custom Spotify-Inspired Punjabi Music Lounge

The **Music Lounge** (`src/containers/personal-interests/music-player/`) is an integrated music streaming application engineered to replicate Spotify's desktop and web experience, featuring live audio streaming and rich interactive animations.

### 🔐 Direct JioSaavn API & DES-ECB Audio Decryption
- **Decryption Engine (`src/lib/jiosaavn.ts`)**: JioSaavn protects media URLs using a DES-ECB cipher. The portfolio decrypts these encrypted media tokens on-the-fly using `node-forge` and secret key `38346591`.
- **High-Fidelity Streaming**: Decrypted endpoints are transformed to request 160kbps AAC audio streams (`_160.mp4`), delivering CD-quality audio with instantaneous buffering.
- **Next.js Route Handlers**:
  - `/api/music/search?q={query}`: Live song search with 1-hour ISR revalidation cache (`next: { revalidate: 3600 }`).
  - `/api/music/song?id={songId}`: Metadata and decrypted stream URL lookup by song ID.

### 🎶 100 Curated Punjabi Songs Across 5 Genres
Centralized in `src/data/punjabi-genres.ts`, the music player includes 100 curated tracks categorized into 5 distinct mood playlists:
1. **Bhangra / Party** (20 songs): Diljit Dosanjh (*Lover*, *Born To Shine*, *Kinni Kinni*), Karan Aujla (*52 Bars*, *Admiring You*), Sharry Maan (*3 Peg*), Sukhbir (*Ishq Tera Tadpave*).
2. **Motivational & Gym** (20 songs): Sidhu Moose Wala (*The Last Ride*, *295*, *So High*, *Famous*), AP Dhillon (*Excuses*), Amrit Maan, Jerry.
3. **Rap / Hip-Hop** (20 songs): Karan Aujla (*Softly*, *Winning Speech*), Shubh (*Baller*, *No Love*, *Cheques*), Bohemia, Divine, Wazir Patar.
4. **Sufi / Devotional** (20 songs): Satinder Sartaaj (*Udaarian*, *Sajjan Raazi*, *Masoomiyat*), Amrinder Gill, Kanwar Grewal.
5. **Folk / Traditional** (20 songs): Gurdas Maan (*Challa*, *Dil Da Mamla Hai*), Kulwinder Billa (*Time Table*), Surinder Kaur, Yamla Jatt.

### 🎛️ Interactive Visualizations & Controls
- **Spinning Vinyl Record**: 360° continuous turntable rotation synchronized with audio playback state, smoothly transitioning to pause when playback stops.
- **Live Bouncing Audio Equalizer**: Dynamic CSS waveform visualizer bars that bounce realistically while audio is playing.
- **5-Second Circular Auto-Slider**: Genre pills, artist quick-presets, and recommended track chips auto-slide forward every 5 seconds. Features infinite circular wrapping, smooth easing, and automatic pause on mouse hover or browser tab blur.
- **Full Player Features**: Scrubbable seek slider with live elapsed/remaining timestamps, volume slider with mute toggle, repeat modes (*Off*, *Repeat All*, *Repeat One*), next/previous navigation, and persistent liked song toggles.

---

## 💻 2. Apple-Inspired Projects Showcase

The **Projects Showcase** (`src/app/projects/project-list.tsx` & `src/components/ui/apple-cards-carousel.tsx`) delivers a portfolio browsing experience inspired by Apple product showcases.

### 🖼️ 16:10 Uncropped Mockup Viewports
- Standardized `aspect-[16/10]` viewport frames prevent awkward cropping, stretching, or cutting off of application interfaces.
- Subtle inner glows and borders (`bg-neutral-950/60 p-2 sm:p-3 rounded-2xl`) frame each project beautifully.

### 🔄 5-Second Infinite Circular Auto-Slide Carousel
- The project carousel automatically advances every 5 seconds, cycling back from the final project to the beginning seamlessly.
- Built-in tick timer (50ms interval) calculates smooth progress updates.
- Auto-sliding automatically pauses when the user hovers over the carousel, opens a detail modal dialog, or switches browser tabs.

### 🔀 Dual View Modes: Carousel & Responsive Grid
- **Apple Cards Carousel**: Swipeable, horizontally scrollable layout with smooth spring animations.
- **Responsive Multi-Column Grid**: Direct toggle to a grid view for rapid side-by-side scanning of all projects.

### 🔍 Real-Time Search & Category Filters
- **Live Search**: Instant keyword search indexing project titles, descriptions, and tech stack tags (e.g. `React`, `C++`, `FastAPI`, `Gemini`).
- **Category Filter Pills**: Quick filters for *All Projects*, *AI & Machine Learning*, *Full-Stack Web*, *Automation & Tools*, and *Management Systems & C++*.

### 🪟 Interactive Modal Dialogs
- Clicking any card triggers an animated Radix Dialog modal powered by `motion/react`.
- Displays comprehensive project context, architectural overview, tech stack badges, direct GitHub repository links, and live Vercel/Render deployment buttons.

---

## 🌌 3. Personal Universe & Bento Grid

The **About Me** section (`src/containers/about-me/` & `src/containers/personal-interests/`) arranges personal narrative and capabilities in an asymmetric Bento Grid:
- **3D Interactive Universe**: Three.js WebGL canvas and `@react-three/fiber` providing interactive depth and reactive particle physics.
- **Interactive 3D Tech Stack Cloud**: Dynamic tag cloud visualizer presenting core skills across languages, frameworks, databases, and DevOps tools.
- **Resume Card**: Embedded preview modal and one-click PDF export targeting `/public/resume.pdf`.
- **Social Connect Grid**: Direct links to GitHub, LinkedIn, Twitter/X, and Email.

---

## 📅 4. Career & Education Timeline

The **Timeline** section (`src/components/ui/timeline.tsx` & `src/data/experience.tsx`) documents professional experience and academic achievements:
- **Chronological Vertical Timeline**: Interactive timeline spanning 2022 to present.
- **Educational Milestones**: Highlighting B.Tech in Information Technology at JMIT Radaur, coursework, and technical milestones.
- **Achievement & Credential Drawers**: Interactive modals showcasing credentials, project deliverables, and technical certifications.

---

## 🌗 5. Adaptive Themes & Design System

- **Seamless Light / Dark Modes**: Built on `next-themes`, reacting instantly to system preferences or manual toggles with zero layout shift or hydration flicker.
- **Cross-Browser Scrollbar Standard**: `.no-scrollbar` styling eliminates unsightly scrollbars across Chrome, Safari, Firefox, and Edge while maintaining smooth natural scrolling.
- **Fluid Micro-Interactions**: Hover scales, magnetic buttons, text flips, and expandable images driven by `motion/react` v12.
