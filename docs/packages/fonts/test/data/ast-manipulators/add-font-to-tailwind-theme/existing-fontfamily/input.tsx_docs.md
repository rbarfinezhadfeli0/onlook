# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/add-font-to-tailwind-theme/existing-fontfamily/input.tsx`
- **Type**: TypeScript
- **Size**: 422 bytes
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
            fontFamily: {
                roboto: ['var(--font-roboto)', 'sans-serif'],
            },
        },
    },
    plugins: [],
};

export default config;
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/add-font-to-tailwind-theme/existing-fontfamily/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
