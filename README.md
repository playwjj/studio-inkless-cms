# Inkless CMS — Sanity Content Studio

This repository contains the Sanity Content Studio for the Inkless CMS project. The Studio is
built on Sanity v4 and provides two primary content types: Article and Category. It is intended
as a lightweight authoring interface for managing content.

## Contents

- Project overview
- Quick start
- Available scripts
- Configuration & environment
- Schema (data models) overview
- Deployment & publishing
- Contributing and support

## Project overview

Key files and locations:

- `sanity.config.ts` — Studio configuration (projectId: `1v5sgjv7`, dataset: `production`).
- `sanity.cli.ts` — CLI configuration and deployment options (appId present, autoUpdates enabled).
- `schemaTypes/` — Project schemas (see `articleType.ts`, `categoryType.ts`, `index.ts`).

The Studio includes the Vision plugin (`@sanity/vision`) for running GROQ queries inside the Studio.

## Quick start

Prerequisites:

- Node.js (recommended 18+)
- npm, pnpm, or yarn

Install dependencies:

```bash
npm install
```

Run the Studio locally in development mode (hot reload):

```bash
npm run dev
```

Build a production (static) version of the Studio:

```bash
npm run build
```

Preview the built studio locally:

```bash
npm run start
```

Note: `sanity dev` runs the development server, while `sanity build` outputs a static site suitable for hosting.

## Available scripts

From `package.json`:

- `npm run dev` — Start the Sanity Studio in development mode.
- `npm start` — Serve the built static Studio (preview).
- `npm run build` — Create a production build of the Studio.
- `npm run deploy` — Deploy the Studio using the Sanity CLI (requires Sanity project access).
- `npm run deploy-graphql` — Deploy the GraphQL schema for the Sanity project (if needed).

## Configuration & environment

Core configuration lives in `sanity.config.ts` and `sanity.cli.ts`:

- projectId: `1v5sgjv7`
- dataset: `production`

If you need to run the Studio against a different Sanity project or dataset (for example, in CI),
use environment variables or an alternate configuration file to supply `projectId` and `dataset`.

To use the Sanity CLI for actions that require authentication (for example, `sanity deploy`),
log in locally:

```bash
npx sanity login
```

## Schema (data models) overview

The repository defines two document types in `schemaTypes/`:

- Article (`schemaTypes/articleType.ts`)
  - Fields:
    - `title` (string, required)
    - `slug` (slug, generated from `title`, required)
    - `publishedAt` (datetime, defaults to now, required)
    - `cover` (image, optional)
    - `categories` (array of references to `category`, optional — supports multiple categories)
    - `body` (Portable Text — array of `block`)

- Category (`schemaTypes/categoryType.ts`)
  - Fields:
    - `name` (string, required)
    - `slug` (slug, generated from `name`, required)
    - `description` (string, optional)
    - `publishedAt` (datetime, defaults to now, required)

To add a new schema:

1. Create a new file under `schemaTypes/` that exports a `defineType({ ... })` schema.
2. Import and add the new schema to the `schemaTypes` array in `schemaTypes/index.ts`.

## Deployment & publishing

You can deploy the Studio in several ways:

- Use Sanity's built-in deployment via `npm run deploy` (Sanity project credentials and access required).
- Build the static Studio with `npm run build` and host the output on your chosen static host (Netlify, Vercel, etc.).

If you need a GraphQL API for front-end consumption, run:

```bash
npm run deploy-graphql
```

This will deploy the project GraphQL schema to Sanity (GraphQL support must be enabled and you must have the required permissions).

## Contributing & support

To contribute:

1. Fork the repository and create a branch for your changes.
2. Add or update schemas, Studio customizations, or configuration.
3. Open a pull request describing the change and any migration steps or rollbacks.

Troubleshooting tips:

- Confirm Node and npm versions are supported.
- Run `npx sanity debug` to inspect Sanity environment details.
- Ensure you have access to the `projectId` / `dataset` specified in `sanity.config.ts`.

## Developer notes & tips

- Use the Vision tool inside the Studio to test GROQ queries (`@sanity/vision` is enabled).
- If you change schema and need to migrate data, consider using `sanity dataset export` / `sanity dataset import`.

## License

This project is licensed under the MIT License — see the `LICENSE` file in the repository root for details.


