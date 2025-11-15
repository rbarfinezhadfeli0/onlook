# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/remove-font-from-tailwind-theme/multiple-fonts/expected.tsx`
- **Type**: TypeScript
- **Size**: 402 bytes
- **Lines**: 13

## Source Preview

```tsx
import type { Config } from 'tailwindcss';
const config: Config = {
  content: ['./pages/**/*.{js,ts,jsx,tsx,mdx}', './components/**/*.{js,ts,jsx,tsx,mdx}', './app/**/*.{js,ts,jsx,tsx,mdx}'],
  theme: {
    extend: {
      fontFamily: {
        inter: ['var(--font-inter)', 'sans-serif'],
        poppins: ['var(--font-poppins)', 'sans-serif']
      }
    }
  },
  plugins: []
};
export default config;
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/remove-font-from-tailwind-theme/multiple-fonts/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
