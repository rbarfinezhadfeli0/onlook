# Documentation: expected.ts

## File Metadata
- **Path**: `packages/fonts/test/data/create-local-font-config/basic-local-font/expected.ts`
- **Type**: TypeScript
- **Size**: 334 bytes
- **Lines**: 14

## Source Preview

```ts
export const customFont = localFont({
  src: [{
    path: "./fonts/custom-regular.woff2",
    weight: "400",
    style: "normal"
  }, {
    path: "./fonts/custom-bold.woff2",
    weight: "700",
    style: "normal"
  }],
  variable: "--font-custom-font",
  display: "swap",
  fallback: ["system-ui", "sans-serif"],
  preload: true
}); 
```

## Overview

File located at `packages/fonts/test/data/create-local-font-config/basic-local-font/expected.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
