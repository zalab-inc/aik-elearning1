# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 16 e-learning application built with React 19, TypeScript, and Tailwind CSS v4. The project uses the Next.js App Router architecture and has the React Compiler enabled.

## Tech Stack

- **Framework**: Next.js 16.0.1 with App Router
- **React**: 19.2.0 (latest)
- **TypeScript**: Configured with strict mode
- **Styling**: Tailwind CSS v4 (using @tailwindcss/postcss)
- **React Compiler**: Enabled in next.config.ts
- **Package Manager**: pnpm (note: pnpm-lock.yaml is present)
- **Fonts**: Geist Sans and Geist Mono via next/font/google

## Development Commands

```bash
# Start development server (http://localhost:3000)
pnpm dev

# Build for production
pnpm build

# Start production server
pnpm start

# Run linter
pnpm lint
```

## Project Structure

```
src/
  app/              # App Router pages and layouts
    layout.tsx      # Root layout with Geist fonts
    page.tsx        # Home page
    globals.css     # Global styles with Tailwind v4 theme
public/             # Static assets (SVG icons)
```

## Key Configuration Details

### TypeScript
- Path alias configured: `@/*` maps to `./src/*`
- Strict mode enabled
- Target: ES2017

### Tailwind CSS v4
- Uses the new inline theme syntax in globals.css with `@theme inline`
- CSS variables defined in :root for theming (--background, --foreground)
- Custom font variables: --font-geist-sans and --font-geist-mono
- Supports dark mode via prefers-color-scheme

### React Compiler
- Enabled in next.config.ts with `reactCompiler: true`
- Automatically optimizes React components at build time

### ESLint
- Uses Next.js recommended configs (core-web-vitals and typescript)
- Ignores: .next/, out/, build/, next-env.d.ts

## Architecture Notes

- This project uses the **App Router** (not Pages Router)
- Root layout in src/app/layout.tsx handles font loading and global HTML structure
- Metadata is exported from layout.tsx for SEO
- All routes should be created as directories within src/app/ with page.tsx files
- Server Components are the default; mark with 'use client' only when needed
