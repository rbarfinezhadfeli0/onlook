# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/remove-font-declaration/local-font/expected.tsx`
- **Type**: TypeScript
- **Size**: 353 bytes
- **Lines**: 13

## Source Preview

```tsx
import { Inter } from 'next/font/google';
import localFont from 'next/font/local';
export const inter = Inter({
  subsets: ['latin'],
  weight: ['400', '700'],
  style: ['normal'],
  variable: '--font-inter',
  display: 'swap'
});
export const anotherFont = localFont({
  src: './fonts/another.woff2',
  variable: '--font-another',
  display: 'swap'
});
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/remove-font-declaration/local-font/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
