# Next.js Page Builder

## Purpose

Build a complete Next.js page or route — including the correct rendering strategy (SSG, SSR, ISR, or client-side), data fetching pattern, metadata, and file structure.

## When to Use

Use this skill when the user asks Claude to:

- Build a new Next.js page or route
- Choose the right rendering strategy for a page
- Set up `generateStaticParams`, `getServerSideProps`, or App Router fetching
- Add page metadata (`title`, `description`, Open Graph)
- Build a dynamic route in Next.js

## Inputs

- Page name and purpose
- Data requirements: static, dynamic, user-specific (optional)
- Next.js version: App Router (v13+) or Pages Router (optional, default: App Router)
- Dynamic route parameters if applicable (optional)
- Auth or session requirements (optional)

## Workflow

1. Identify the page's data requirements:
   - Static data (known at build time) → Static Generation (SSG)
   - Dynamic data per request → Server-Side Rendering (SSR)
   - Revalidated static data → Incremental Static Regeneration (ISR)
   - User-specific data → Client-side fetching (after auth check)
2. Choose the correct Next.js pattern for the selected strategy.
3. Build the page file structure:
   - App Router: `app/page.tsx`, `app/[slug]/page.tsx`, `layout.tsx`
   - Pages Router: `pages/index.tsx`, `pages/[slug].tsx`
4. Write data fetching:
   - App Router: `async` server components, `fetch` with `cache` options
   - Pages Router: `getStaticProps`, `getServerSideProps`, `getStaticPaths`
5. Add metadata using `export const metadata` (App Router) or `<Head>` (Pages Router).
6. Write the page component — clean, server-first where possible.
7. Return the complete file(s) with correct imports and structure.

## Rules

- Default to App Router patterns unless the user specifies Pages Router.
- Prefer server components — only use `"use client"` when interactivity or browser APIs are needed.
- Always add page metadata (title, description minimum).
- Handle loading and error states: `loading.tsx` and `error.tsx` for App Router.
- Use TypeScript — type all props and params.
- Do not fetch data in client components when it can be fetched on the server.

## Output

Return all relevant Next.js files in labeled code blocks:
- The page file (`page.tsx`)
- Metadata export
- `loading.tsx` if the page fetches data
- Any supporting types
