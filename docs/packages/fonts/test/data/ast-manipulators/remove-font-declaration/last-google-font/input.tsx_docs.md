# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/remove-font-declaration/last-google-font/input.tsx`
- **Type**: TypeScript
- **Size**: 371 bytes
- **Lines**: 16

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
    src: './fonts/custom.woff2',
    variable: '--font-custom',
    display: 'swap',
});
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/remove-font-declaration/last-google-font/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
