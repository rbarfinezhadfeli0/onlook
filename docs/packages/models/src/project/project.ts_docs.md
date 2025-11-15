# Documentation: project.ts

## File Metadata
- **Path**: `packages/models/src/project/project.ts`
- **Type**: TypeScript
- **Size**: 416 bytes
- **Lines**: 21

## Source Preview

```ts
export interface Project {
    id: string;
    name: string;
    metadata: {
        createdAt: Date;
        updatedAt: Date;
        previewImg: PreviewImg | null;
        description: string | null;
        tags: string[];
    };
}

export interface PreviewImg {
    type: 'storage' | 'url';
    storagePath?: {
        bucket: string;
        path: string;
    };
    url?: string;
    updatedAt: Date | null;
}
```

## Overview

File located at `packages/models/src/project/project.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
