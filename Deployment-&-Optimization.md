# 🌐 Deployment & Optimization

This guide covers deploying the portfolio to **Vercel** and maximizing performance, accessibility, caching, and SEO.

---

## 🚀 1. Deploying to Vercel (Recommended)

1. Push your latest commits to GitHub (`origin main`).
2. Visit the [Vercel Dashboard](https://vercel.com) and click **Add New > Project**.
3. Import your `Portfolio` repository (`https://github.com/Jashan-randhawa/Portfolio`).
4. Framework preset will automatically detect **Next.js**.
5. Build and Output settings are pre-configured:
   - **Build Command**: `yarn build` (executes `next build --webpack`)
   - **Install Command**: `yarn install`
6. Click **Deploy**.

Every subsequent push to the `main` branch automatically triggers a production build and deployment to your production domain (e.g. `jashan2978.vercel.app`).

---

## ⚡ 2. Performance Optimization Techniques

### Turbopack Development Engine
The local development workflow runs on Next.js Turbopack (`next dev --turbopack`), written in Rust, delivering sub-second Hot Module Replacement (HMR) across all 3D canvas and dynamic audio components.

### Webpack Production Stability
To guarantee seamless compatibility with cryptography libraries (`node-forge`) and complex motion bundles on Vercel serverless environments, production builds utilize Next.js's Webpack builder via:
```json
"scripts": {
  "build": "next build --webpack"
}
```

### Media Caching & ISR
- **Audio API Caching**: Requests to the JioSaavn API in `/src/lib/jiosaavn.ts` utilize Next.js Incremental Static Regeneration caching (`next: { revalidate: 3600 }`), preventing redundant upstream requests and ensuring instantaneous search responses.
- **Client-Side Media Stream Decryption**: Decrypted direct audio URLs are processed efficiently without proxy bottlenecks, allowing audio to stream directly from JioSaavn's high-speed CDN to HTML5 audio elements.

### Image Optimization (`next/image`)
All project thumbnails, vinyl album art, and 16:10 mockups use Next.js's built-in `<Image />` component:
- Automatic WebP/AVIF format conversion and compression.
- Responsive `sizes` attributes preventing Cumulative Layout Shifts (CLS).
- High-priority preloading (`priority={index < 2}`) for above-the-fold mockups.

---

## 📈 3. Telemetry & Analytics

The project includes built-in real-user monitoring (RUM):
- **`@vercel/analytics`**: Real-time traffic, page view, and visitor interaction analytics.
- **`@vercel/speed-insights`**: Real-time tracking of Google Core Web Vitals (LCP, FID, CLS, INP).

---

## 🔍 4. SEO & Open Graph Metadata

Configured in `src/app/layout.tsx`:
- Descriptive title, description, and canonical URL.
- Open Graph (`og:image`, `og:title`, `og:description`) for rich embed previews on LinkedIn, Twitter/X, and messaging apps.
- Favicon set in `public/` supporting both dark and light modes.
