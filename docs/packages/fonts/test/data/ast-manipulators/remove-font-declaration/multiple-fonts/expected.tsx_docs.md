# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/remove-font-declaration/multiple-fonts/expected.tsx`
- **Type**: TypeScript
- **Size**: 352 bytes
- **Lines**: 14

## Source Preview

```tsx
import { Inter, Poppins } from 'next/font/google';
export const inter = Inter({
  subsets: ['latin'],
  weight: ['400', '700'],
  style: ['normal'],
  variable: '--font-inter',
  display: 'swap'
});
export const poppins = Poppins({
  subsets: ['latin'],
  weight: ['400', '600'],
  style: ['normal'],
  variable: '--font-poppins',
  display: 'swap'
});
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/remove-font-declaration/multiple-fonts/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
