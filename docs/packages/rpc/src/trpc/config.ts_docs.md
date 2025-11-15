# Documentation: config.ts

## File Metadata
- **Path**: `packages/rpc/src/trpc/config.ts`
- **Type**: TypeScript
- **Size**: 213 bytes
- **Lines**: 11

## Source Preview

```ts
export interface EditorServerOptions {
    dev?: boolean;
    port?: number;
    prefix?: string;
}

export const editorServerConfig: EditorServerOptions = {
    dev: true,
    port: 8080,
    prefix: '/trpc',
};
```

## Overview

File located at `packages/rpc/src/trpc/config.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
