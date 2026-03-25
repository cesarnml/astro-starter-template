# Clean Astro Starter Template

Minimal Astro starter template with Tailwind CSS v4, TypeScript, Astro checks, ESLint, Prettier, and a lightweight shared layout for new frontend projects.

This workspace is Bun-first. Use `bun install` and `bun run ...` for local development and AI-assisted setup.

## Includes

- Astro 6
- Tailwind CSS v4 via `@tailwindcss/vite`
- TypeScript and `astro check` for Astro project validation
- Prettier with `prettier-plugin-astro`
- `prettier-plugin-tailwindcss` for Tailwind class sorting
- ESLint with `eslint-plugin-astro` and accessibility rules
- Shared `BaseLayout` and global stylesheet
- Bun lockfile and Bun-friendly scripts

## Quick Start

1. Install dependencies:

```sh
bun install
```

2. Start the local development server:

```sh
bun run dev
```

3. Build the site:

```sh
bun run build
```

4. Validate the starter:

```sh
bun run verify
```

## Starter Shape

- `src/pages/index.astro` provides a simple landing page that explains the starter and template workflow.
- `src/layouts/BaseLayout.astro` holds the shared document shell and default metadata.
- `src/styles/global.css` loads Tailwind CSS globally.
- `astro.config.mjs` configures Astro with the Tailwind Vite plugin.
- `.prettierrc.mjs` enables Astro formatting and Tailwind class sorting.

## Scripts

```sh
bun run dev
bun run check
bun run clean
bun run verify
bun run build
bun run preview
bun run lint
bun run prettier:check
bun run prettier:format
```

## Using as a Template

This repository is intended to be used as a clean starting point for new Astro projects.

Typical workflow:

1. Create a new repository from this template.
2. Rename the project in `package.json`.
3. Update the page metadata, landing page copy, and README for the new project.
4. Start building features from a lightweight baseline.

## License

This project is licensed under the [MIT License](./LICENSE).
