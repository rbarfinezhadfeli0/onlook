# Documentation: types.ts

## File Metadata
- **Path**: `packages/file-system/src/types.ts`
- **Type**: TypeScript
- **Size**: 499 bytes
- **Lines**: 25

## Source Preview

```ts
export interface FileEntry {
    name: string;
    path: string;
    isDirectory: boolean;
    size?: number;
    modifiedTime?: Date;
    children?: FileEntry[];
}

export interface FileInfo {
    path: string;
    name: string;
    isDirectory: boolean;
    isFile: boolean;
    size: number;
    createdTime: Date;
    modifiedTime: Date;
    accessedTime: Date;
}

export interface FileChangeEvent {
    type: 'create' | 'update' | 'delete' | 'rename';
    path: string;
    oldPath?: string;
}
```

## Overview

File located at `packages/file-system/src/types.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
