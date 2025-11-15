# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/remove-font-from-tailwind-theme/multiple-fonts/input.tsx`
- **Type**: TypeScript
- **Size**: 546 bytes
- **Lines**: 21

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
                roboto: ['var(--font-roboto)', 'sans-serif'],
                poppins: ['var(--font-poppins)', 'sans-serif'],
            },
        },
    },
    plugins: [],
};

export default config;
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/remove-font-from-tailwind-theme/multiple-fonts/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
