# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/server/src/sandbox/index.ts`
- **Type**: TypeScript
- **Size**: 553 bytes
- **Lines**: 22

## Source Preview

```ts
export const start = async (sandboxId: string): Promise<{
    previewUrl: string,
    editorUrl: string
}> => {
    return {
        previewUrl: `http://localhost:8084`,
        editorUrl: `http://localhost:8080`,
    };
};

export const stop = async (sandboxId: string) => {
    return {
        previewUrl: `http://localhost:8084`,
        editorUrl: `http://localhost:8080`,
    };
};

export const status = async (sandboxId: string) => {
    return {
        previewUrl: `http://localhost:8084`,
        editorUrl: `http://localhost:8080`,
    };
};
```

## Overview

File located at `apps/web/server/src/sandbox/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
