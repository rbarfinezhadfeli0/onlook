# Documentation: types.ts

## File Metadata
- **Path**: `packages/code-provider/src/types.ts`
- **Type**: TypeScript
- **Size**: 8412 bytes
- **Lines**: 298

## Source Preview

```ts
import type { SandboxFile } from '@onlook/models';

/**
 * Please note that `args` should only contain primitive types so it can be serialized to JSON.
 * This is important so each method below can be called by a LLM.
 */

export interface WriteFileInput {
    args: {
        path: string;
        content: string | Uint8Array;
        overwrite?: boolean;
    };
}
export interface WriteFileOutput {
    success: boolean;
}

export interface StatFileInput {
    args: {
        path: string;
    };
}

export interface StatFileOutput {
    type: 'file' | 'directory';
    // the following fields are not actively used and are set to optional
    // if the code leverages these fields then you may update them to required
    isSymlink?: boolean;
    size?: number;
    mtime?: number;
    ctime?: number;
    atime?: number;
}

export interface RenameFileInput {
    args: {
        oldPath: string;
        newPath: string;
    };
}
export interface RenameFileOutput {}

export interface ListFilesInput {
    args: {
        path: string;
    };
}
export interface ListFilesOutputFile {
    name: string;
    type: 'file' | 'directory';
    isSymlink: boolean;
}
export interface ListFilesOutput {
    files: ListFilesOutputFile[];
}

export interface ReadFileInput {
    args: {
        path: string;
    };
}
export type ReadFileOutputFile = SandboxFile & { toString: () => string };
export interface ReadFileOutput {
    file: ReadFileOutputFile;
}

export interface DeleteFilesInput {
    args: {
        path: string;
        recursive?: boolean;
    };
}
export interface DeleteFilesOutput {}

export interface DownloadFilesInput {
    args: {
        path: string;
    };
}
export interface DownloadFilesOutput {
    url?: string;
}

export interface CopyFilesInput {
    args: {
        sourcePath: string;
        targetPath: string;
        recursive?: boolean;
        overwrite?: boolean;
    };
}
export interface CopyFileOutput {}

export interface CreateDirectoryInput {
    args: {
        path: string;
    };
}
export interface CreateDirectoryOutput {}
```

## Overview

File located at `packages/code-provider/src/types.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
