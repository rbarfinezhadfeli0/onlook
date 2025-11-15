# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/merge-local-font-sources/no-src-property/input.tsx`
- **Type**: TypeScript
- **Size**: 173 bytes
- **Lines**: 6

## Source Preview

```tsx
import localFont from 'next/font/local';

export const noSrcFont = localFont({
    src: './fonts/placeholder.woff2',
    variable: '--font-no-src',
    display: 'swap',
}); 
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/merge-local-font-sources/no-src-property/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
