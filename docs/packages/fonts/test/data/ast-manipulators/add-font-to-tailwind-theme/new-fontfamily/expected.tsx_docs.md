# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/add-font-to-tailwind-theme/new-fontfamily/expected.tsx`
- **Type**: TypeScript
- **Size**: 398 bytes
- **Lines**: 15

## Source Preview

```tsx
import type { Config } from 'tailwindcss';
const config: Config = {
  content: ['./pages/**/*.{js,ts,jsx,tsx,mdx}', './components/**/*.{js,ts,jsx,tsx,mdx}', './app/**/*.{js,ts,jsx,tsx,mdx}'],
  theme: {
    extend: {
      colors: {
        primary: '#3b82f6'
      },
      fontFamily: {
        inter: ["var(--font-inter)", "sans-serif"]
      }
    }
  },
  plugins: []
};
export default config;
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/add-font-to-tailwind-theme/new-fontfamily/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
