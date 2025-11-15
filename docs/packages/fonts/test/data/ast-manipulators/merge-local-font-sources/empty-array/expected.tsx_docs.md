# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/merge-local-font-sources/empty-array/expected.tsx`
- **Type**: TypeScript
- **Size**: 223 bytes
- **Lines**: 9

## Source Preview

```tsx
import localFont from 'next/font/local';
export const emptyFont = localFont({
  src: [{
    path: "./fonts/empty-regular.woff2",
    weight: "400",
    style: "normal"
  }],
  variable: '--font-empty',
  display: 'swap'
});
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/merge-local-font-sources/empty-array/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
