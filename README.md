# John Web Dev

A drop-in context file that teaches **Claude Code** how to build modern websites well — opinionated conventions for **Next.js (App Router) + React + TailwindCSS**.

Point Claude Code at [`reference.md`](./reference.md) and it stops guessing: it knows your theming approach, when to reach for Server vs Client Components, which UI/animation/3D libraries to install, how to keep layouts compact, and the gotchas that usually bite.

---

## Quick start

Run this from the root of **your** project (where your `CLAUDE.md` lives or will live):

```bash
# 1. Pull the reference into your project
curl -fsSL https://raw.githubusercontent.com/Valx01P/john-web-dev/main/reference.md -o web-dev-reference.md

# 2. Import it from CLAUDE.md so Claude Code always loads it as context
echo "@web-dev-reference.md" >> CLAUDE.md
```

That's it. Claude Code auto-loads `CLAUDE.md` on every session, and the `@web-dev-reference.md` line pulls the full guide in alongside whatever else your `CLAUDE.md` already says.

> **No `CLAUDE.md` yet?** The `echo` command above creates one. Already have project conventions in there? The import just appends — your existing rules stay, the web-dev guide joins them.

---

## Why this works

Claude Code reads `CLAUDE.md` from your project root at the start of every session and follows `@path` imports inside it. So:

```
your-project/
  CLAUDE.md              ← contains:  @web-dev-reference.md
  web-dev-reference.md   ← this guide
  src/...
```

Every prompt you send now carries these conventions as background context — no need to re-explain your stack or paste examples each time.

Prefer to keep your root tidy? Drop it anywhere and adjust the import path:

```bash
mkdir -p .claude && curl -fsSL https://raw.githubusercontent.com/Valx01P/john-web-dev/main/reference.md -o .claude/web-dev-reference.md
echo "@.claude/web-dev-reference.md" >> CLAUDE.md
```

---

## What's inside `reference.md`

- **Build conventions** — install libraries freely, minimal comments, modern UI inspiration (Vercel / Linear / Robinhood), compact UX over long scrolls
- **Theming** — 3 brand colors + dark mode driven by CSS variables in `globals.css`, wired into Tailwind
- **UX patterns** — shadcn/ui components for dropdowns, tabs, popovers, dialogs, confirm-before-delete
- **Responsive layout** — Tailwind flex/grid, breakpoints, fluid sizing with `clamp()`
- **Server vs Client Components** — when to add `"use client"`, what stays on the server
- **App Router** — file-based routing, special files, React hooks rules
- **Visual content** — icons, custom SVGs, illustrations, images via `next/image`, React Three Fiber 3D, brand-aligned gradients
- **Fonts & favicons** — `next/font` optimization, App Router favicon auto-wiring
- **Metadata / SEO** — site-wide and per-route metadata, Open Graph
- **Animations** — GSAP + `useGSAP`, ScrollTrigger, timelines, reduced-motion
- **Gotchas** — hydration mismatches, `0 && <X/>`, dark-mode flash, browser APIs in render, and more

---

## Stack covered

Next.js (App Router) · React · TailwindCSS · shadcn/ui · GSAP · React Three Fiber · `next/font` · `next/image`

---

## Staying up to date

Re-run the download command any time to grab the latest version:

```bash
curl -fsSL https://raw.githubusercontent.com/Valx01P/john-web-dev/main/reference.md -o web-dev-reference.md
```

---

## License

Free to use, copy, and adapt.
