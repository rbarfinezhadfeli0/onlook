# Documentation: screenshot.ts

## File Metadata
- **Path**: `packages/utility/src/screenshot.ts`
- **Type**: TypeScript
- **Size**: 182 bytes
- **Lines**: 4

## Source Preview

```ts
export function getScreenshotPath(projectId: string, mimeType: string) {
    const extension = mimeType.split('/')[1];
    return `public/${projectId}/${Date.now()}.${extension}`;
}
```

## Overview

File located at `packages/utility/src/screenshot.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
