# Astro + Tailwind + ESLint + Prettier Starter

This repository is a reusable Astro starter template for quickly bootstrapping new projects with a clean frontend baseline.

## Included

- Astro
- Tailwind CSS v4 via `@tailwindcss/vite`
- Prettier with `prettier-plugin-astro`
- ESLint with `eslint-plugin-astro`
- Astro accessibility lint rules
- A minimal shared `BaseLayout`
- Bun-based scripts and lockfile

## Current Structure

This starter is intentionally lightweight. It includes:

- a minimal Astro page in `src/pages/`
- a reusable layout in `src/layouts/BaseLayout.astro`
- global Tailwind styles in `src/styles/global.css`
- formatting and linting config for Astro files

It does not yet include:

- component libraries
- CMS integration
- authentication
- testing frameworks
- deployment configuration

## Using as a Template

This repository is intended to be reusable as a personal GitHub template for new Astro projects.

Typical workflow:

1. mark the repository as a GitHub template
2. create a new repository from this template
3. rename the project in `package.json`
4. update the README, page metadata, and layout defaults for the new project
5. start feature-specific work from a clean baseline

Using a template repository keeps the starter files while giving each new project its own clean Git history.

## Scripts

Install dependencies:

```sh
bun install
```

Start the local development server:

```sh
bun run dev
```

Build the site:

```sh
bun run build
```

Preview the production build locally:

```sh
bun run preview
```

Run ESLint:

```sh
bun run lint
```

Check formatting:

```sh
bun run prettier:check
```

Format files:

```sh
bun run prettier:format
```

## Conventions

- Use Conventional Commit syntax for commit messages.
- Keep shared document markup in `BaseLayout`.
- Keep formatter and linting configuration close to Astro defaults unless there is a clear project need.
- Use Bun for dependency management and scripts in this starter.

Examples:

- `feat: add blog post card component`
- `fix: correct layout metadata handling`
- `docs: update starter README`
