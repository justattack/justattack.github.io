# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the Just Attack LLC business website built with Astro. The site is a static site generator project deployed to GitHub Pages, designed to showcase custom software development services and attract small business clients.

## Development Commands

| Command | Description |
|---------|-------------|
| `npm install` | Install dependencies |
| `npm run dev` | Start development server at localhost:4321 |
| `npm run build` | Build production site to ./dist/ |
| `npm run preview` | Preview production build locally |
| `npm run astro` | Run Astro CLI commands |

## Architecture & Structure

### Tech Stack
- **Framework**: Astro (static site generator)
- **TypeScript**: Strict configuration extending astro/tsconfigs/strict
- **Deployment**: GitHub Pages via GitHub Actions
- **CI/CD**: Automated deployment on push to main branch

### Project Structure
```
src/
├── assets/          # Static assets (logos, images)
├── components/      # Astro components
├── layouts/         # Page layouts
└── pages/           # File-based routing
public/              # Static files served at root
.github/workflows/   # GitHub Actions deployment
```

### Key Files
- `astro.config.mjs`: Basic Astro configuration (currently minimal)
- `tsconfig.json`: TypeScript configuration with strict settings
- `.github/workflows/deploy-github-pages.yaml`: CI/CD pipeline for GitHub Pages
- `PRD.md`: Comprehensive product requirements document detailing business goals, site structure, and implementation plan

### Deployment Process
The site automatically deploys to GitHub Pages when changes are pushed to the main branch. The workflow:
1. Installs dependencies with `npm ci`
2. Builds the site with `npm run build`
3. Uploads the dist/ folder as a GitHub Pages artifact
4. Deploys to GitHub Pages environment

### Business Context
According to the PRD, this is a business website for Just Attack LLC targeting small-medium businesses (10-100 employees) for:
- Custom web applications ($3k-$8k packages)
- Legacy system modernization ($5k-$15k packages)
- AI business automation ($2k-$10k packages)

The site should maintain a professional, premium positioning with red/black/white branding and focus on generating 2-3 qualified leads per month.

## Development Notes

- The current codebase appears to be a starter template that needs to be customized per the PRD specifications
- Logo assets are already present in src/assets/
- GitHub Pages deployment is configured and working
- The site should be rebuilt to match the business requirements outlined in PRD.md