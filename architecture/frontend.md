# Frontend Architecture

The front‑end is a **Next.js 14 (App Router)** SPA with **React 18**.
The architecture balances **server‑side rendering (SSR)**, **static site generation (SSG)**, and **client‑side hydration** for a fast, SEO‑friendly
UX.

## 3.1 Project Structure

```
frontend/
├─ app/
│  ├─ (auth)/
│  ├─ dashboard/
│  ├─ products/
│  └─ layout.tsx
├─ components/
├─ hooks/
├─ lib/
├─ public/
├─ styles/
└─ tsconfig.json
```

- **app/** – Next.js App Router (pages & layout).
- **components/** – Reusable UI primitives.
- **hooks/** – Custom data fetching (`useProducts`, `useAuth`).
- **lib/** – API clients, auth utilities, types.

## 3.2 Core Technologies

| Feature           | Tech                                   | Why                                       |
| ----------------- | -------------------------------------- | ----------------------------------------- |
| **Framework**     | Next.js 14 (App Router)                | Built‑in routing, SSR, ISR, edge runtime  |
| **Language**      | TypeScript 5.x                         | Type safety, IDE support                  |
| **UI Library**    | Radix UI + TailwindCSS                 | Accessible primitives + utility‑first CSS |
| **State**         | React Query (TanStack)                 | Server state, caching, background refresh |
| **Auth**          | NextAuth.js (Keycloak provider)        | OIDC, session cookies, JWT                |
| **Forms**         | React Hook Form + zod                  | Lightweight forms + schema validation     |
| **Testing**       | Jest + React Testing Library + Cypress | Unit + E2E                                |
| **CI**            | GitHub Actions                         | Deploy to Vercel / Netlify / Cloud Run    |
| **SSR**           | Edge Runtime                           | Fast initial paint, CDN caching           |
| **Styling**       | CSS Modules / Tailwind                 | Scoped styles, global utilities           |
| **Accessibility** | axe-core, Storybook                    | WCAG checks                               |

## 3.3 Data Flow

1. **Client** → **Next.js** (Edge/Server)
2. Next.js calls **GraphQL** endpoint via `@apollo/client` or `react-query` + REST.
3. **GraphQL** returns typed data; the frontend hydrates and caches via React Query.
4. On user actions → mutation via Apollo / React Query → optimistic UI → cache update.

## 3.4 Authentication Flow

- **Login** – Keycloak OIDC, PKCE for mobile.
- **Session** – NextAuth stores session in HttpOnly cookie (`.auth`).
- **API** – JWT passed automatically via `Authorization: Bearer <token>` header.
- **SSR** – On server side, `next-auth` reads cookie and validates JWT.

## 3.5 SSR / SSG / ISR

| Page               | Rendering Strategy | Cache TTL |
| ------------------ | ------------------ | --------- |
| `/products/[slug]` | SSR (dynamic)      | 30 s      |
| `/dashboard`       | SSG + Revalidation | 1 h       |
| `/blog/*`          | ISR                | 24 h      |
| `/auth/*`          | Edge               | 5 min     |

> **Tip** – Use `next-headers` to set `Cache-Control` headers per page.

## 3.6 Build & Deployment

```bash
# Local dev
npm run dev

# Build
npm run build

# Deploy to Vercel
vercel --prod

# Deploy to Cloud Run (GCP)
gcloud run deploy frontend --image gcr.io/${PROJECT_ID}/frontend:latest
```

## 3.7 Observability

- **Error Tracking** – Sentry (client + server).
- **Performance** – Web Vitals, Lighthouse.
- **Analytics** – Plausible (self‑hosted) or PostHog.

## 3.8 Component Library

```
components/
├─ Button/
│  ├─ Button.tsx
│  ├─ button.css
│  └─ index.ts
├─ Card/
├─ Input/
```

- All components use **Radix UI** primitives for accessibility.
- `tailwind.config.js` extends colors for brand palette.

## 3.9 Example Hook – `useProducts`

```ts
import { useQuery } from "@tanstack/react-query";
import { api } from "@/lib/api";

export function useProducts() {
    return useQuery(["products"], async () => {
        const { data } = await api.get("/products");
        return data;
    });
}
```
