# 🚀 Getting Started

This guide walks you through setting up and running Jashanpreet Singh's developer portfolio locally on your machine.

---

## 📋 Prerequisites

Ensure you have the following installed:
- **Node.js**: `>= 18.18.0` (Recommended: `v20.x` or `v22.x`)
- **Package Manager**: **Yarn** (`yarn >= 1.22.x`, recommended) or **npm** (`npm >= 9.x`)
- **Git**: For version control

---

## 📥 1. Clone the Repository

```bash
git clone https://github.com/Jashan-randhawa/Portfolio.git
cd Portfolio
```

---

## 📦 2. Install Dependencies

Using Yarn (recommended):
```bash
yarn install
```

Or using npm:
```bash
npm install
```

---

## 🏃 3. Run Local Development Server

Launch the Next.js development server with Turbopack for high-speed HMR:

```bash
yarn dev
# or
npm run dev
```

Open your browser and navigate to:
👉 **`http://localhost:3000`**

The development server provides instantaneous Hot Module Replacement as you edit components in `src/` or data in `src/data/`.

---

## 🛠️ Available Scripts

| Script | Command (Yarn) | Command (npm) | Description |
|---|---|---|---|
| **Development** | `yarn dev` | `npm run dev` | Starts Next.js with Turbopack (`next dev --turbopack`) |
| **Production Build** | `yarn build` | `npm run build` | Compiles optimized build via Webpack (`next build --webpack`) |
| **Start Production** | `yarn start` | `npm run start` | Serves the compiled production build locally |
| **Linting** | `yarn lint` | `npm run lint` | Runs ESLint 9 to verify code standards and type safety |

---

## 🏗️ 4. Build for Production

Before pushing changes or deploying, verify that the project builds with zero warnings or errors:

```bash
yarn build
```

This generates the production `.next` distribution folder with pre-rendered static routes and optimized server components.
