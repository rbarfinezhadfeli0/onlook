# Documentation: expected.ts

## File Metadata
- **Path**: `packages/fonts/test/data/create-local-font-config/complex-font-name/expected.ts`
- **Type**: TypeScript
- **Size**: 450 bytes
- **Lines**: 18

## Source Preview

```ts
export const myCustomFont = localFont({
  src: [{
    path: "./fonts/my-custom-font-regular.woff2",
    weight: "400",
    style: "normal"
  }, {
    path: "./fonts/my-custom-font-bold.woff2",
    weight: "700",
    style: "normal"
  }, {
    path: "./fonts/my-custom-font-italic.woff2",
    weight: "400",
    style: "italic"
  }],
  variable: "--font-my-custom-font",
  display: "swap",
  fallback: ["system-ui", "sans-serif"],
  preload: true
}); 
```

## Overview

File located at `packages/fonts/test/data/create-local-font-config/complex-font-name/expected.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
