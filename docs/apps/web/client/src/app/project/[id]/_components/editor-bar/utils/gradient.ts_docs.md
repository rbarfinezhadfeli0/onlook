# Documentation: gradient.ts

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/utils/gradient.ts`
- **Type**: TypeScript
- **Size**: 337 bytes
- **Lines**: 7

## Source Preview

```ts
export const hasGradient = (bgImage?: string): boolean => {
    return !!(bgImage && 
              bgImage !== 'none' && 
              (bgImage.includes('gradient') || 
               bgImage.includes('linear-gradient') || 
               bgImage.includes('radial-gradient') || 
               bgImage.includes('conic-gradient')));
}; 
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/editor-bar/utils/gradient.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
