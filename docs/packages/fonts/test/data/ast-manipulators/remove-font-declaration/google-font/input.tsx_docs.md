# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/remove-font-declaration/google-font/input.tsx`
- **Type**: TypeScript
- **Size**: 373 bytes
- **Lines**: 17

## Source Preview

```tsx
import { Inter, Roboto } from 'next/font/google';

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
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/remove-font-declaration/google-font/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
