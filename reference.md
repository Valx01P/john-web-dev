# Next.js + Tailwind Website Reference

Compact technical reference for building websites with Next.js (App Router), React, and TailwindCSS.

---

## Build conventions (read first)

- **Install whatever you need.** `npm i <package>` is free game — reach for libraries over reinventing (icons, headless components, animation, 3D, forms, validation, dates).
- **Keep comments minimal.** Comment for *context* (why, non-obvious gotcha), never to narrate what the code already says. Strip filler comments before shipping.
- **Take inspiration from modern UIs:** Robinhood (clean financial layouts, generous whitespace), Reddit (density, dark mode, threaded content), Vercel (monochrome + vivid accent, sharp typography, subtle gradients), Linear (keyboard-first, micro-interactions), AWS Console / Google Cloud Console (dense functional UIs, tabs everywhere). When in doubt, copy the layout patterns these use.
- **Prefer compact UX over long scrolls.** Use dropdowns, tabs, popovers, and modals to keep pages tight (see *UX Patterns*).
- **Animations: GSAP.** Use `gsap` + `@gsap/react`'s `useGSAP` hook. Pick one animation library and stay there.
- **Theme with CSS variables.** Define 3 brand colors (primary / secondary / neutral) in `globals.css`. Dark mode is on by default.
- **Visuals should be brand-aligned.** Use npm asset packages, custom SVGs, 3D via React Three Fiber, or curated image URLs — never random stock. Lean on gradients (see *Visual content*).
- **Legal pages only when you have a reason.** Add `/terms`, `/privacy`, `/cookies` when you collect user data, have accounts, take payments, or run tracking. A static marketing site usually doesn't need them.

---

## Theming: 3 colors + dark mode in `globals.css`

One source of truth. Change these lines and the whole site re-skins.

```css
/* src/app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

:root {
  --primary:   #0ea5e9;
  --secondary: #f43f5e;
  --neutral:   #64748b;

  --bg: #ffffff;
  --fg: #0f172a;
}

.dark {
  --bg: #0a0a0a;
  --fg: #e5e7eb;
}

html, body { background: var(--bg); color: var(--fg); }
```

Wire variables into Tailwind so `bg-primary`, `text-secondary` work:

```js
// tailwind.config.js
module.exports = {
  darkMode: "class",
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {
      colors: {
        primary:   "var(--primary)",
        secondary: "var(--secondary)",
        neutral:   "var(--neutral)",
        bg:        "var(--bg)",
        fg:        "var(--fg)",
      },
    },
  },
}
```

**Dark mode toggle:**
```jsx
"use client"
import { useState, useEffect } from "react"

export default function ThemeToggle() {
  const [dark, setDark] = useState(false)

  useEffect(() => {
    const saved = localStorage.getItem("theme") === "dark"
    setDark(saved)
    document.documentElement.classList.toggle("dark", saved)
  }, [])

  const toggle = () => {
    const next = !dark
    setDark(next)
    document.documentElement.classList.toggle("dark", next)
    localStorage.setItem("theme", next ? "dark" : "light")
  }

  return <button onClick={toggle}>{dark ? "☀️" : "🌙"}</button>
}
```

Prevent the white flash on dark loads by setting the class before React hydrates — inline `<script>` in `<head>` that reads `localStorage` and sets `documentElement.classList`.

---

## UX Patterns: compactness over scroll

Reach for these instead of stacking everything vertically. **Recommendation: install [shadcn/ui](https://ui.shadcn.com/)** — Radix-based, copy-paste components, dark-mode aware, matches the Vercel/Linear aesthetic.

```bash
npx shadcn@latest init
npx shadcn@latest add dropdown-menu tabs popover dialog alert-dialog sheet
```

| Use case | Component | Notes |
|---|---|---|
| Account / settings menu | `DropdownMenu` | Click-triggered, anchored, keyboard nav |
| Switch between related views | `Tabs` | Replaces multiple pages or long scroll |
| Click popup (filter, share, info) | `Popover` | Lightweight, click-outside dismisses |
| Modal with content | `Dialog` | Forms, detail views |
| **Confirm destructive action** | `AlertDialog` | "Are you sure?" — required for deletes |
| Side panel (mobile menu, cart) | `Sheet` | Slides in from edge |

Alternative if shadcn is overkill: **Headless UI** (`@headlessui/react`) for raw, unstyled primitives.

**Tabs example:**
```jsx
import { Tabs, TabsList, TabsTrigger, TabsContent } from "@/components/ui/tabs"

<Tabs defaultValue="overview">
  <TabsList>
    <TabsTrigger value="overview">Overview</TabsTrigger>
    <TabsTrigger value="activity">Activity</TabsTrigger>
    <TabsTrigger value="settings">Settings</TabsTrigger>
  </TabsList>
  <TabsContent value="overview"><Overview /></TabsContent>
  <TabsContent value="activity"><Activity /></TabsContent>
  <TabsContent value="settings"><Settings /></TabsContent>
</Tabs>
```

**Confirm dialog example:**
```jsx
import { AlertDialog, AlertDialogTrigger, AlertDialogContent, AlertDialogAction, AlertDialogCancel } from "@/components/ui/alert-dialog"

<AlertDialog>
  <AlertDialogTrigger asChild><button>Delete</button></AlertDialogTrigger>
  <AlertDialogContent>
    <h2>Delete this item?</h2>
    <p>This cannot be undone.</p>
    <AlertDialogCancel>Cancel</AlertDialogCancel>
    <AlertDialogAction onClick={handleDelete}>Delete</AlertDialogAction>
  </AlertDialogContent>
</AlertDialog>
```

---

## Tailwind: Responsive Layout

Mobile-first: default classes apply at all sizes; prefixed classes (`md:`, `lg:`) apply at that breakpoint and up.

Breakpoints: `sm` 640 · `md` 768 · `lg` 1024 · `xl` 1280 · `2xl` 1536

### Flex
```jsx
<nav className="flex items-center justify-between gap-4 px-6 py-4">
  <Logo />
  <ul className="hidden md:flex gap-6">…</ul>
</nav>

<section className="flex flex-col md:flex-row gap-8">…</section>
```

### Grid
```jsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  {items.map(i => <Card key={i.id} {...i} />)}
</div>

<div className="grid gap-6 [grid-template-columns:repeat(auto-fit,minmax(280px,1fr))]">…</div>
```

### `clamp()` for fluid sizing
`clamp(min, preferred, max)` scales smoothly with viewport — kills most media queries for type and spacing.

```jsx
<h1 className="text-[clamp(2rem,5vw,4.5rem)] font-bold leading-tight">Heading</h1>
<section className="px-[clamp(1rem,5vw,4rem)] py-[clamp(2rem,8vw,6rem)]">…</section>
```

---

## Client vs Server Components

**Default = Server Component.** Renders on the server, ships zero JS, can `await fetch()` directly, cannot use hooks or browser APIs.

**Add `"use client"` at the top of the file** when the component needs:
- `useState`, `useEffect`, `useRef`, any hook
- Event handlers (`onClick`, `onChange`…)
- Browser APIs (`window`, `localStorage`, `IntersectionObserver`)

```jsx
// components/MobileMenu.jsx
"use client"
import { useState } from "react"

export default function MobileMenu() {
  const [open, setOpen] = useState(false)
  return <button onClick={() => setOpen(!open)}>{open ? "Close" : "Menu"}</button>
}
```

Keep `page.js` and `layout.js` as Server Components. Mark only interactive pieces (menu, accordion, form) as Client. Server Components can import and render Client Components freely.

---

## File-based Routing (App Router)

```
src/app/
  layout.js              root layout, defines <html><body>
  page.js                /
  globals.css
  about/page.js          /about
  blog/[slug]/page.js    /blog/:slug (dynamic)
  api/submit/route.js    POST /api/submit
  loading.js             streaming UI
  not-found.js           custom 404
  favicon.ico            auto-wired
```

Special files: `page` (route UI), `layout` (persistent wrapper), `loading`, `error`, `not-found`, `route` (API).

---

## React Hooks (Client Components only)

```jsx
"use client"
import { useState, useEffect, useRef } from "react"

const [count, setCount] = useState(0)
const [user, setUser] = useState(null)

useEffect(() => {
  const id = setInterval(() => setCount(c => c + 1), 1000)
  return () => clearInterval(id)   // cleanup on unmount / dep change
}, [])                              // [] = mount only

useEffect(() => {
  fetch("/api/data").then(r => r.json()).then(setData)
}, [])

const sectionRef = useRef(null)
<section ref={sectionRef}>…</section>
```

**Rules:** call hooks at the top level only (never inside `if`, `for`, or after an early return), and only inside Client Components.

---

## Conditional Rendering

```jsx
{user ? <Dashboard user={user} /> : <SignIn />}

{isOpen && <Menu />}

<h2>{title || "Untitled"}</h2>

{loading
  ? <Spinner />
  : data?.length
    ? <List items={data} />
    : <Empty />}

<div className={`nav ${scrolled ? "bg-black/80 backdrop-blur" : "bg-transparent"}`}>
```

⚠️ `{count && <Badge />}` renders the literal `0` when `count === 0`. Use `count > 0 && …`.

---

## Event Handlers

```jsx
<button onClick={() => setOpen(o => !o)}>Toggle</button>

<input
  value={query}
  onChange={(e) => setQuery(e.target.value)}
  onKeyDown={(e) => e.key === "Enter" && submit()}
/>

<form onSubmit={(e) => {
  e.preventDefault()
  fetch("/api/submit", { method: "POST", body: new FormData(e.target) })
}}>…</form>
```

Common: `onClick`, `onChange`, `onSubmit`, `onKeyDown`, `onFocus`, `onBlur`, `onMouseEnter`, `onMouseLeave`, `onScroll`.

---

## JavaScript / Web APIs inside Components

Browser-only APIs (`window`, `document`, `localStorage`, `navigator`, `IntersectionObserver`, `matchMedia`) **must not run during render** — they don't exist on the server. Wrap them in `useEffect` or an event handler.

```jsx
"use client"
useEffect(() => {
  const saved = localStorage.getItem("theme")
  if (saved) document.documentElement.dataset.theme = saved

  const io = new IntersectionObserver(
    entries => entries.forEach(e => e.target.classList.toggle("in-view", e.isIntersecting)),
    { threshold: 0.2 }
  )
  document.querySelectorAll("[data-reveal]").forEach(el => io.observe(el))
  return () => io.disconnect()
}, [])
```

Also useful: `el.scrollIntoView({ behavior: "smooth" })`, `navigator.clipboard.writeText(...)`, `matchMedia("(prefers-reduced-motion: reduce)").matches`.

---

## Visual content

Stay brand-aligned. Don't paste random stock. Pick from these in order of preference:

### Icons (npm packages)
```bash
npm i lucide-react           # primary set — clean, consistent, customizable
npm i @iconify/react         # access to ~200k icons from every popular set
npm i simple-icons           # brand/company logos (GitHub, Discord, Stripe…)
```
```jsx
import { Menu, ArrowRight } from "lucide-react"
import { Icon } from "@iconify/react"

<Menu className="w-6 h-6 text-primary" strokeWidth={1.5} />
<Icon icon="logos:vercel" className="w-8 h-8" />
```

### Custom SVG in JSX
Paste SVG into JSX and rename: `class` → `className`, `stroke-width` → `strokeWidth`. Use `currentColor` so Tailwind text colors flow through.

```jsx
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" className="w-6 h-6 text-primary">
  <path d="M4 12h16" strokeWidth="2" strokeLinecap="round" />
</svg>
```

Good sources for blob shapes, dividers, and decorative SVGs: [Haikei](https://haikei.app/), [Hero Patterns](https://heropatterns.com/), [SVG Repo](https://www.svgrepo.com/).

### Illustrations
```bash
npm i react-undraw-illustrations    # unDraw, recolorable to brand
```
Or download from [unDraw](https://undraw.co/) / [Storyset](https://storyset.com/) and drop SVGs into `/public`. Recolor by swapping fill colors to `var(--primary)`.

### Images via URL
- **Placeholders during dev:** `https://picsum.photos/seed/foo/800/600` or `https://placehold.co/800x600/0ea5e9/fff`
- **Real photos:** Unsplash CDN — `https://images.unsplash.com/photo-{id}?w=1200&q=80`
- Always use `next/image` to get WebP/AVIF + lazy loading. Add the host to `next.config.js`:
```js
images: { remotePatterns: [{ protocol: "https", hostname: "images.unsplash.com" }] }
```

### 3D with React Three Fiber
For hero scenes, product showcases, or animated brand objects. Looks expensive, isn't.
```bash
npm i three @react-three/fiber @react-three/drei
```
```jsx
"use client"
import { Canvas } from "@react-three/fiber"
import { OrbitControls, Environment, useGLTF, Float } from "@react-three/drei"

function Model() {
  const { scene } = useGLTF("/models/logo.glb")
  return <primitive object={scene} scale={1.5} />
}

export default function Hero3D() {
  return (
    <Canvas camera={{ position: [0, 0, 5] }} className="!h-[500px]">
      <ambientLight intensity={0.4} />
      <directionalLight position={[5, 5, 5]} />
      <Float speed={2} rotationIntensity={0.5}>
        <Model />
      </Float>
      <OrbitControls enableZoom={false} autoRotate />
      <Environment preset="city" />
    </Canvas>
  )
}
```
Free `.glb` models: [Poly Haven](https://polyhaven.com/models) (CC0), [Sketchfab](https://sketchfab.com/) (filter "Downloadable" + CC). Generate from text with [Meshy](https://www.meshy.ai/) or [Luma](https://lumalabs.ai/).

### Gradients (brand-aligned, used intelligently)
Reuse the CSS variables so gradients re-skin with the theme.

```jsx
{/* Linear brand sweep */}
<div className="bg-gradient-to-br from-primary via-secondary to-neutral text-white">

{/* Vercel-style radial spotlight on dark */}
<div className="bg-bg bg-[radial-gradient(circle_at_50%_0%,var(--primary)_0%,transparent_50%)]">

{/* Conic orb (Linear/Stripe vibe) */}
<div className="bg-[conic-gradient(from_180deg_at_50%_50%,var(--primary),var(--secondary),var(--primary))]
                blur-3xl opacity-40 rounded-full">

{/* Mesh gradient via stacked radials — soft, modern */}
<div className="bg-[radial-gradient(at_20%_20%,var(--primary)_0,transparent_50%),radial-gradient(at_80%_80%,var(--secondary)_0,transparent_50%)]">

{/* Text gradient */}
<h1 className="bg-gradient-to-r from-primary to-secondary bg-clip-text text-transparent">
```

Rules of thumb:
- Use gradients for **backgrounds and accents**, never long text.
- On dark themes, prefer **radial gradients with high blur and low opacity** sitting behind content.
- Keep gradient endpoints inside the brand palette — never random colors.

---

## Favicons (App Router auto-wiring)

Drop files in `src/app/` — Next.js generates the `<link>` tags:
- `favicon.ico`
- `icon.png` or `icon.svg`
- `apple-icon.png` (180×180)
- `opengraph-image.png` (1200×630, social previews)

Override per-route by placing different files in any route folder.

---

## Fonts (`next/font`, auto-optimized, zero layout shift)

**Google Fonts:**
```js
// src/app/layout.js
import { Inter, Space_Grotesk } from "next/font/google"

const body = Inter({ subsets: ["latin"], weight: ["400","500","700"], variable: "--font-body" })
const display = Space_Grotesk({ subsets: ["latin"], weight: ["500","700"], variable: "--font-display" })

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={`${body.variable} ${display.variable}`}>
      <body className="font-[var(--font-body)]">{children}</body>
    </html>
  )
}
```

**Local fonts (prefer `.woff2` — smallest, all modern browsers):**
```js
import localFont from "next/font/local"

const brand = localFont({
  src: [
    { path: "./fonts/Brand-Regular.woff2", weight: "400" },
    { path: "./fonts/Brand-Bold.woff2",    weight: "700" },
  ],
  variable: "--font-brand",
  display: "swap",
})
```

Convert `.ttf`/`.otf` → `.woff2` with [Transfonter](https://transfonter.org/) — typically ~50% smaller than `.woff`.

---

## Metadata / SEO

```js
// app/layout.js — site-wide unless overridden
export const metadata = {
  metadataBase: new URL("https://example.com"),
  title: { default: "Site Name", template: "%s · Site Name" },
  description: "Short site description.",
  openGraph: {
    title: "Site Name",
    description: "Short site description.",
    url: "https://example.com",
    siteName: "Site Name",
    images: [{ url: "/og.png", width: 1200, height: 630 }],
  },
  twitter: { card: "summary_large_image", images: ["/og.png"] },
  icons: { icon: "/favicon.ico", apple: "/apple-icon.png" },
}

// app/about/page.js — per-route override
export const metadata = { title: "About", description: "About this site." }
```

---

## Animations: GSAP

```bash
npm i gsap @gsap/react
```

`useGSAP` is the React-aware wrapper around `useEffect` — handles cleanup automatically and scopes selectors to a ref.

```jsx
"use client"
import { useRef } from "react"
import { useGSAP } from "@gsap/react"
import gsap from "gsap"

export default function Hero() {
  const root = useRef(null)

  useGSAP(() => {
    gsap.from(".hero-title", { y: 40, opacity: 0, duration: 0.8, ease: "power3.out" })
    gsap.from(".hero-cta",   { y: 20, opacity: 0, duration: 0.6, delay: 0.3 })
  }, { scope: root })

  return (
    <section ref={root}>
      <h1 className="hero-title">Welcome</h1>
      <button className="hero-cta">Get started</button>
    </section>
  )
}
```

**ScrollTrigger** for scroll-driven animations:
```jsx
import { ScrollTrigger } from "gsap/ScrollTrigger"
gsap.registerPlugin(ScrollTrigger, useGSAP)

useGSAP(() => {
  gsap.from(".reveal", {
    y: 60, opacity: 0, duration: 1,
    scrollTrigger: { trigger: ".reveal", start: "top 80%" },
  })
}, { scope: root })
```

**Timelines** for sequenced animations:
```jsx
const tl = gsap.timeline()
tl.from(".logo", { y: -20, opacity: 0 })
  .from(".nav-link", { y: -10, opacity: 0, stagger: 0.08 }, "-=0.2")
  .from(".hero", { opacity: 0 })
```

Reserve plain Tailwind transitions (`transition-all hover:scale-105`) for tiny hover/focus states. Everything else goes through GSAP.

Respect reduced motion: `if (matchMedia("(prefers-reduced-motion: reduce)").matches) return`.

---

## HTML Entities in JSX

JSX treats `{}` as JS, so raw HTML entities are flaky in dynamic contexts.

- Type the real character: `©`, `→`, `—`, `…`, `'`
- Escape via JS string: `{"\u00A9"} 2026`
- Apostrophe lint: use `&apos;`, `'`, or wrap in `{}`

```jsx
<p>© 2026 — see you soon.</p>
<p>{"Don't"} miss it.</p>
```

---

## Legal pages (only if you actually need them)

Add these routes when the site:
- has user accounts / auth
- collects form data, emails, or any PII
- takes payments
- uses non-essential cookies or third-party tracking

If none of that applies (pure marketing/landing/portfolio), skip them.

```
src/app/
  terms/page.js
  privacy/page.js
  cookies/page.js
```

Link from the footer. Use a generator like [Termly](https://termly.io/) or a lawyer for the actual text — never write your own from scratch. A cookie consent banner is only needed if you set non-essential cookies; auth/session cookies don't require one.

---

## Suggested project structure

```
src/
  app/
    layout.js
    page.js
    globals.css
    about/page.js
    api/submit/route.js
  components/
    ui/                   shadcn components
    Nav.jsx
    Hero.jsx
    Footer.jsx
    ThemeToggle.jsx
  lib/
    utils.js
public/
  images/
  icons/
  models/                 .glb files for Three.js
tailwind.config.js
next.config.js
```

---

## Quick gotchas

- Browser APIs in render → use `useEffect`
- `{0 && <X />}` renders `0` → use `count > 0 && …`
- Hooks/handlers in Server Component → add `"use client"`
- `class` and `for` in JSX → `className` and `htmlFor`
- Hydration mismatch from `Date.now()` / `Math.random()` / `localStorage` in render → move to `useEffect`
- Dark-mode flash on load → set the `dark` class via inline script in `<head>` before hydration
- Images: prefer `next/image` (auto WebP/AVIF, lazy-loaded, no CLS); add remote hostnames to `next.config.js`
- GSAP `registerPlugin` only in Client Components
- React Three Fiber `<Canvas>` only in Client Components; lazy-load it for first-paint perf
