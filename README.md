# @deweb.id/ui-kit

[![CI](https://github.com/deweb-id/ui-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/deweb-id/ui-kit/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

Modern React 19 & Tailwind CSS v4 component library and 4-Tier semantic design token system for the Deweb ecosystem.

- **Documentation**: [ui.deweb.id](https://ui.deweb.id)
- **Built With**: React 19, TypeScript, Tailwind CSS v4, CSS Tokens
- **Ready For**: Vite + React, Next.js, Astro, and Tailwind CSS v4 token consumers (Vue, Svelte, Laravel Blade)

---

## Installation

```bash
# Bun
bun add @deweb.id/ui-kit

# npm
npm install @deweb.id/ui-kit

# pnpm
pnpm add @deweb.id/ui-kit
```

### Peer Dependencies

- `react` (`^19.2.7`)
- `react-dom` (`^19.2.7`)
- `react-router-dom` (`^7.18.1`)
- `tailwindcss` (`v4`)

---

## CSS Setup (Tailwind CSS v4)

Import the design tokens and register the package source in your global CSS file (`src/index.css` or `app/globals.css`):

```css
@import "tailwindcss";
@import "@deweb.id/ui-kit/css/ui-kit.css";
@source "../node_modules/@deweb.id/ui-kit/dist";
```

---

## Quick Start

```tsx
import { Button, Card, CardHeader, CardTitle, CardContent } from '@deweb.id/ui-kit'

export function Example() {
  return (
    <Card>
      <CardHeader>
        <CardTitle>Deweb UI Kit</CardTitle>
      </CardHeader>
      <CardContent>
        <Button variant="primary">Get Started</Button>
      </CardContent>
    </Card>
  )
}
```

---

## Subpath Exports

Import specific modules for optimal tree-shaking:

```tsx
import { Button } from '@deweb.id/ui-kit/components/button'
import { DataTable } from '@deweb.id/ui-kit/components/table'
import { DataView } from '@deweb.id/ui-kit/components/dashboard/dataview'
```

---

## Development

```bash
bun install
bun run build
bun test
```

## License

[MIT](./LICENSE)
