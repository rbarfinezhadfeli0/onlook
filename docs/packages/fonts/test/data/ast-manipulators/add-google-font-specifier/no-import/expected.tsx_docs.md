# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/ast-manipulators/add-google-font-specifier/no-import/expected.tsx`
- **Type**: TypeScript
- **Size**: 202 bytes
- **Lines**: 6

## Source Preview

```tsx
import localFont from 'next/font/local';
import { Inter } from "next/font/google";
export const customFont = localFont({
  src: './fonts/custom.woff2',
  variable: '--font-custom',
  display: 'swap'
});
```

## Overview

File located at `packages/fonts/test/data/ast-manipulators/add-google-font-specifier/no-import/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
