# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/remove-font-from-tailwind-theme/non-existent-font/input.tsx`
- **Type**: TypeScript
- **Size**: 420 bytes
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
                inter: ['var(--font-inter)', 'sans-serif'],
            },
        },
    },
    plugins: [],
};

export default config;
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/remove-font-from-tailwind-theme/non-existent-font/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
