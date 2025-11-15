# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/merge-local-font-sources/array-to-array/expected.tsx`
- **Type**: TypeScript
- **Size**: 587 bytes
- **Lines**: 25

## Source Preview

```tsx
import localFont from 'next/font/local';
export const customFont = localFont({
  src: [{
    path: './fonts/custom-regular.woff2',
    weight: '400',
    style: 'normal'
  }, {
    path: './fonts/custom-bold.woff2',
    weight: '700',
    style: 'normal'
  }, {
    path: "./fonts/custom-black.woff2",
    weight: "900",
    style: "normal"
  }, {
    path: "./fonts/custom-light.woff2",
    weight: "300",
    style: "normal"
  }],
  variable: '--font-custom',
  display: 'swap'
});
export const anotherFont = localFont({
  src: './fonts/another.woff2',
  variable: '--font-another'
});
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/merge-local-font-sources/array-to-array/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
