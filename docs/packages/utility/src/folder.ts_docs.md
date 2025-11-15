# Documentation: folder.ts

## File Metadata
- **Path**: `packages/utility/src/folder.ts`
- **Type**: TypeScript
- **Size**: 189 bytes
- **Lines**: 6

## Source Preview

```ts
/**
 * Normalizes a path by removing empty segments and double slashes
 */
export const normalizePath = (path: string): string => {
    return path.split('/').filter(Boolean).join('/');
};
```

## Overview

File located at `packages/utility/src/folder.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
