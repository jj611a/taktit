# SaaS Frontend Planning & Architecture

A bulletproof frontend architecture optimized for user experience (UX), speed, responsiveness, and clean maintainable code.

---

## 1. Tech Stack & Framework
- **Core Framework**: React (Next.js App Router) or Vue (Nuxt.js).
  * *Recommendation*: **Next.js (App Router)** for built-in Server Components (RSC), SSR/SSG hybrid capabilities, and SEO optimization.
- **Language**: TypeScript (mandatory for type safety across API boundaries).
- **Styling**: Tailwind CSS + component libraries like shadcn/ui or Radix UI for accessible foundations.

---

## 2. Project Organization & Directory Structure
```text
src/
├── app/                  # Next.js App Router (pages, layouts, API routes)
├── components/           # Reusable UI components
│   ├── ui/               # Primitive base components (buttons, inputs from shadcn)
│   └── shared/           # Business-specific shared components (Navbar, Sidebar)
├── features/             # Feature-based folders (domain-driven design)
│   ├── billing/          # Components, hooks, types related to billing
│   └── dashboard/        # Components, hooks, types related to dashboard
├── hooks/                # Global React hooks
├── lib/                  # Third-party configurations (stripe, supabase, axios)
├── services/             # API client wrappers and fetchers
├── store/                # Global state management
└── types/                # Global TypeScript type definitions
```

---

## 3. State Management & Data Fetching
- **Server State (Caching/Syncing)**: React Query (TanStack Query) or SWR to handle caching, background refetching, pagination, and optimistic updates.
- **Global UI State**: Zustand (lightweight, store-based) or Jotai (atomic state). Avoid Redux Toolkit unless the app state is exceptionally complex and transactional.
- **Form State**: React Hook Form + Zod (for schema validation).

---

## 4. Multi-Tenant Routing & Authentication Integration
- **Layouts**:
  * `(marketing)/`: Landing page, pricing, docs, contact.
  * `(auth)/`: Login, registration, password recovery (no navbars/sidebars).
  * `(dashboard)/[tenantId]/`: Protected application views scoped per tenant.
- **Middleware**: Next.js Middleware to:
  * Validate session token cookies.
  * Redirect unauthenticated users to `/login`.
  * Resolve custom domains or tenant subdomains (e.g., `tenantname.saas.com` to `/dashboard/tenantname`).

---

## 5. Performance, SEO & Core Web Vitals
- **Image Optimization**: Use Next.js `<Image />` component with modern formats (WebP/AVIF) and explicit dimensions.
- **Code Splitting**: Dynamic imports (`next/dynamic` or `React.lazy`) for heavy components (e.g., charts, rich text editors).
- **SEO & Meta**: Proper metadata objects, JSON-LD schemas, sitemaps.xml, and dynamic robots.txt.
- **Analytics & Tracking**: PostHog or Umami (privacy-focused analytics) + Google Tag Manager.
