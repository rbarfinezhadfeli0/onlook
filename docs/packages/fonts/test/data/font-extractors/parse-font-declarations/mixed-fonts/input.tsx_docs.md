# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/font-extractors/parse-font-declarations/mixed-fonts/input.tsx`
- **Type**: TypeScript
- **Size**: 577 bytes
- **Lines**: 22

## Source Preview

```tsx
import { Inter } from 'next/font/google';
import localFont from 'next/font/local';

export const inter = Inter({
    subsets: ['latin'],
    weight: ['400', '700'],
    variable: '--font-inter',
});

export const customFont = localFont({
    src: [
        { path: './fonts/custom-regular.woff2', weight: '400', style: 'normal' },
        { path: './fonts/custom-bold.woff2', weight: '700', style: 'normal' },
    ],
    variable: '--font-custom',
});

// This should be ignored as it's not exported
const notExported = Inter({
    subsets: ['latin'],
    weight: ['400'],
});
```

## Overview

File located at `packages/fonts/test/data/font-extractors/parse-font-declarations/mixed-fonts/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
