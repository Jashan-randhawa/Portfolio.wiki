# 🌐 Deployment & Optimization

This guide covers deploying the portfolio to **Vercel** and maximizing performance, accessibility, and SEO.

---

## 🚀 1. Deploying to Vercel (Recommended)

1. Push your latest commits to GitHub.
2. Visit [Vercel Dashboard](https://vercel.com) and click **Add New > Project**.
3. Import your `Portfolio` repository.
4. Framework preset will automatically detect **Next.js**.
5. Click **Deploy**.

Every subsequent push to the `main` or `master` branch will automatically trigger a production build and deploy to your custom domain (e.g. `jashan2978.vercel.app`).

---

## ⚡ 2. Performance Optimization Techniques

### Turbopack Engine
The development workflow uses Turbopack (`next dev --turbopack`), written in Rust, delivering sub-second Hot Module Replacement (HMR) even with heavy 3D and animation libraries.

### Image Optimization (`next/image`)
All project thumbnails and avatar images use Next.js's built-in `<Image />` component:
- Automatic WebP/AVIF format conversion.
- Responsive `sizes` attributes to prevent layout shifts (CLS).
- Lazy loading by default for off-screen cards.

### Code Splitting & Dynamic Imports
Heavy 3D canvases and particle systems (Three.js and tsParticles) are dynamically imported with `next/dynamic` and `ssr: false` to keep initial page load bundles minimal.

---

## 📈 3. Telemetry & Analytics

The project includes built-in real-user monitoring (RUM):
- **`@vercel/analytics`**: Privacy-friendly traffic, page view, and visitor analytics.
- **`@vercel/speed-insights`**: Real-time tracking of Google Core Web Vitals (LCP, FID, CLS, INP).

---

## 🔍 4. SEO & Open Graph Metadata

Configured in `src/app/layout.tsx`:
- Descriptive title, description, and canonical URL.
- Open Graph (`og:image`, `og:title`, `og:description`) for rich link cards on LinkedIn, Twitter, and WhatsApp.
- Favicon set in `public/` supporting both dark and light modes.
