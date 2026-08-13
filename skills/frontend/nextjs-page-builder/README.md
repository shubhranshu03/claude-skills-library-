# Next.js Page Builder

Build complete Next.js pages with the right rendering strategy, data fetching, metadata, and file structure.

## What It Does

This skill selects the correct Next.js rendering pattern (SSG, SSR, ISR, or client-side), writes the full page with App Router patterns as the default, and always adds metadata and loading states.

## Tasks It Handles

- Building App Router pages and layouts
- Choosing and implementing SSG, SSR, ISR, or client-side fetching
- Setting up dynamic routes with `generateStaticParams`
- Adding SEO metadata with `export const metadata`
- Building `loading.tsx` and `error.tsx` files

## Inputs

| Input | Required | Default |
|---|---|---|
| Page name and purpose | Yes | — |
| Data requirements | No | Static |
| Next.js version / router | No | App Router (v13+) |
| Dynamic route params | No | — |
| Auth requirements | No | — |

## How to Use

Copy `SKILL.md` into your Claude project's skills directory, or paste its contents at the start of a Claude conversation.
