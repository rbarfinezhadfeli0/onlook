# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/remove-font-declaration/local-font/input.tsx`
- **Type**: TypeScript
- **Size**: 648 bytes
- **Lines**: 25

## Source Preview

```tsx
import { Inter } from 'next/font/google';
import localFont from 'next/font/local';

export const inter = Inter({
    subsets: ['latin'],
    weight: ['400', '700'],
    style: ['normal'],
    variable: '--font-inter',
    display: 'swap',
});

export const customFont = localFont({
    src: [
        { path: './fonts/custom-regular.woff2', weight: '400', style: 'normal' },
        { path: './fonts/custom-bold.woff2', weight: '700', style: 'normal' },
    ],
    variable: '--font-custom',
    display: 'swap',
});

export const anotherFont = localFont({
    src: './fonts/another.woff2',
    variable: '--font-another',
    display: 'swap',
});
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/remove-font-declaration/local-font/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
