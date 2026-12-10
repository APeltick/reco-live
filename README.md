# Draft frontend template

A strict React single-page application template for building maintainable client-side interfaces.

## Stack

- React 19 and TypeScript 6
- Vite 8
- Material UI 9 with Emotion
- ESLint 10 with type-aware, React, accessibility, security, and compatibility checks
- Stylelint for CSS files and Emotion tagged templates

## Quick start

⚠️ The current `--legacy-peer-deps` exception and its removal criteria are documented in [Known dependency issues](docs/issues/README.md). Add future unresolved issues there using the documented template. ⚠️
```sh
npm ci --legacy-peer-deps
npm run dev
```

Start the dev server with `npm run dev` (runs `vite`).

The development server is available only on `127.0.0.1`. Vite prints the exact URL and port after startup.

Before opening a pull request or submitting the project, run:

```sh
npm run check
```

## Scripts

- `npm run dev` — starts the Vite development server with Hot Module Replacement.
- `npm run typecheck` — runs TypeScript type checking without emitting files.
- `npm run lint:eslint` — runs ESLint and fails on any warning.
- `npm run lint:eslint:fix` — runs ESLint and applies safe automatic fixes.
- `npm run lint:styles` — runs Stylelint on CSS files and CSS in TypeScript sources.
- `npm run lint:styles:fix` — runs Stylelint and applies automatic CSS fixes where available.
- `npm run lint` — runs ESLint, then Stylelint.
- `npm run build` — type-checks the project and creates a Vite production build in `dist/`.
- `npm run audit` — reports dependency vulnerabilities with severity `high` or `critical`.
- `npm run check` — runs type checking, both linters, and the production build; the local quality gate.
- `npm run preview` — serves the existing production build locally.

[All npm commands](docs/commands/README.md)

## Project conventions

- Application code lives in `src/`.
- Application modules use named exports and kebab-case file names.
- ESLint formats JavaScript, TypeScript, and JSX; Prettier is not used.
- Stylelint validates CSS files and CSS written in Emotion tagged templates.
- TypeScript runs with strict compiler settings.

## Documentation

- [Installation](docs/installation/README.md)
- [Development server and production preview](docs/development/README.md)
- [Known dependency issues](docs/issues/README.md)
- [All npm commands](docs/commands/README.md)
- [Git hooks and peer-dependency policy](docs/hooks/README.md)
- [package.json reference](docs/package/README.md)
- [ESLint, Stylelint, and TypeScript quality configuration](docs/eslint/README.md)
