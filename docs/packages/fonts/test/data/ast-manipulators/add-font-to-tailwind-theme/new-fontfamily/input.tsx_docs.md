# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/add-font-to-tailwind-theme/new-fontfamily/input.tsx`
- **Type**: TypeScript
- **Size**: 392 bytes
- **Lines**: 19

## Source Preview

```tsx
import type { Config } from 'tailwindcss';

const config: Config = {
    content: [
        './pages/**/*.{js,ts,jsx,tsx,mdx}',
        './components/**/*.{js,ts,jsx,tsx,mdx}',
        './app/**/*.{js,ts,jsx,tsx,mdx}',
    ],
    theme: {
        extend: {
            colors: {
                primary: '#3b82f6',
            },
        },
    },
    plugins: [],
};

export default config;
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/add-font-to-tailwind-theme/new-fontfamily/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
