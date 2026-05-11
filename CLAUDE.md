# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

GitHub Pages site for [appsmithery.dev](https://appsmithery.dev) — a hub for apps, blogs, projects, and experiments. Currently a coming-soon landing page built with Astro.

## Commands

```bash
npm run dev      # start dev server at localhost:4321
npm run build    # build to dist/
npm run preview  # preview the production build locally
```

## Deployment

Pushing to `main` triggers the GitHub Actions workflow (`.github/workflows/deploy.yml`), which builds the site and deploys to GitHub Pages.

**One-time setup required in GitHub repo settings:** go to Settings → Pages → Source and set it to **GitHub Actions** (not the legacy "Deploy from a branch" mode).

## Important files

- `public/CNAME` — custom domain config (`appsmithery.dev`). Must not be removed or GitHub Pages will drop the custom domain.
- `src/pages/index.astro` — the single landing page (all styles are co-located in this file).

## Architecture

Static site with no adapter (Astro's default static output). No content collections, components, or layouts yet — everything lives in `src/pages/index.astro`. When adding pages, Astro uses file-based routing (`src/pages/about.astro` → `/about`). When adding a blog, use Astro's content collections API (`src/content/blog/`) with a `[slug].astro` dynamic route.
