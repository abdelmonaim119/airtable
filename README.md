# Airtable Interface Extension (TypeScript + Tailwind)

Airtable Interface Extension starter project built with TypeScript, React, and Tailwind CSS.

## Overview

This repository contains an Airtable extension entry point at `frontend/index.tsx` and styling via `frontend/style.css` with Tailwind design tokens mapped to Airtable-style colors.

Current UI state: a responsive "Hello world" screen with animated status dots.

## Tech Stack

- Airtable Blocks SDK (`@airtable/blocks`)
- React 19
- TypeScript 5
- Tailwind CSS 3
- ESLint 9

## Project Structure

- `block.json`: Airtable extension manifest (`frontendEntry` points to `./frontend/index.tsx`)
- `frontend/index.tsx`: Main extension UI component
- `frontend/style.css`: Tailwind entry file (`@tailwind base/components/utilities`)
- `tailwind.config.js`: Tailwind + design token mapping
- `tsconfig.json`: TypeScript compiler settings
- `eslint.config.mjs`: Lint rules for TS/React
- `.block/remote.json`: Linked Airtable base + block IDs

## Prerequisites

- Node.js 18+ (recommended)
- npm 9+
- Airtable account with access to Interface Extensions
- Airtable Blocks CLI available in your environment

## Setup

1. Install dependencies:

```bash
npm install
```

2. Authenticate the Airtable CLI (first time only):

```bash
block login
```

3. Confirm extension link (if needed):

```bash
block whoami
block remote
```

## Development

Run local dev server:

```bash
block run
```

The extension will open in Airtable and hot-reload on changes.

## Quality Checks

Run lint:

```bash
npm run lint
```

Run TypeScript checks:

```bash
npm run typecheck
```

## Deploy / Publish

Create and upload a production build:

```bash
block release
```

## Notes

- `node_modules/`, build output, and local Airtable auth config are excluded via `.gitignore`.
- `.block/remote.json` is currently set to:
  - `baseId`: `appzrl3lcpkZv9CbQ`
  - `blockId`: `blk1yY4eQnJVMymdh`

## License

This project includes `LICENSE.md`.
