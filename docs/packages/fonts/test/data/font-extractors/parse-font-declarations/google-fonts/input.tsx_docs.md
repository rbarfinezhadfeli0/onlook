# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/font-extractors/parse-font-declarations/google-fonts/input.tsx`
- **Type**: TypeScript
- **Size**: 548 bytes
- **Lines**: 23

## Source Preview

```tsx
import { Inter, Roboto, Open_Sans } from 'next/font/google';

export const inter = Inter({
    subsets: ['latin'],
    weight: ['400', '700'],
    style: ['normal'],
    variable: '--font-inter',
    display: 'swap',
});

export const roboto = Roboto({
    subsets: ['latin', 'latin-ext'],
    weight: ['300', '400', '500', '700'],
    style: ['normal', 'italic'],
    variable: '--font-roboto',
    display: 'swap',
});

export const openSans = Open_Sans({
    subsets: ['latin'],
    weight: ['400', '600'],
    variable: '--font-open-sans',
});
```

## Overview

File located at `packages/fonts/test/data/font-extractors/parse-font-declarations/google-fonts/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
