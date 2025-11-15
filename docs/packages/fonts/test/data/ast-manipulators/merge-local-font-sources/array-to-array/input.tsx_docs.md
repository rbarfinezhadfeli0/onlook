# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/merge-local-font-sources/array-to-array/input.tsx`
- **Type**: TypeScript
- **Size**: 425 bytes
- **Lines**: 14

## Source Preview

```tsx
import localFont from 'next/font/local';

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
}); 
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/merge-local-font-sources/array-to-array/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
