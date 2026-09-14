# 🚀 Getting Started

This guide walks you through setting up and running the portfolio project locally on your machine.

---

## 📋 Prerequisites

Ensure you have the following installed:
- **Node.js**: `>= 18.18.0` (Recommended: `v20.x` or `v22.x`)
- **npm** or **yarn**: `npm >= 9.x` or `yarn >= 1.22.x`
- **Git**: For version control

---

## 📥 1. Clone the Repository

```bash
git clone https://github.com/Jashan-randhawa/Portfolio.git
cd Portfolio
```

---

## 📦 2. Install Dependencies

Using npm:
```bash
npm install
```

Or using yarn:
```bash
yarn install
```

---

## 🏃 3. Run Local Development Server

Launch the Next.js development server with Turbopack:

```bash
npm run dev
```

Open your browser and navigate to:
👉 **`http://localhost:3000`**

The application will hot-reload automatically as you edit files in `src/`.

---

## 🛠️ Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Starts Next.js development server with Turbopack (`--turbopack`) |
| `npm run build` | Compiles the production build with type checking and bundle analysis |
| `npm run start` | Runs the compiled production server locally |
| `npm run lint` | Runs ESLint 9 to detect code quality issues and syntax errors |

---

## 🏗️ 4. Build for Production

Before deploying, verify that the project compiles cleanly without TypeScript or ESLint errors:

```bash
npm run build
```

This generates the optimized `.next` distribution folder containing minified client bundles, optimized server components, and static pre-rendered routes.
