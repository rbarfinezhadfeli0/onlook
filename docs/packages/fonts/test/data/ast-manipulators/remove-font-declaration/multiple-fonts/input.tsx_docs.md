# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/remove-font-declaration/multiple-fonts/input.tsx`
- **Type**: TypeScript
- **Size**: 548 bytes
- **Lines**: 25

## Source Preview

```tsx
import { Inter, Roboto, Poppins } from 'next/font/google';

export const inter = Inter({
    subsets: ['latin'],
    weight: ['400', '700'],
    style: ['normal'],
    variable: '--font-inter',
    display: 'swap',
});

export const roboto = Roboto({
    subsets: ['latin'],
    weight: ['300', '400'],
    style: ['normal'],
    variable: '--font-roboto',
    display: 'swap',
});

export const poppins = Poppins({
    subsets: ['latin'],
    weight: ['400', '600'],
    style: ['normal'],
    variable: '--font-poppins',
    display: 'swap',
});
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/remove-font-declaration/multiple-fonts/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
