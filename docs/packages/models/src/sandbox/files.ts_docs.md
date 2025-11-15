# Documentation: files.ts

## File Metadata
- **Path**: `packages/models/src/sandbox/files.ts`
- **Type**: TypeScript
- **Size**: 477 bytes
- **Lines**: 22

## Source Preview

```ts
interface BaseSandboxFile {
    type: 'text' | 'binary';
    path: string;
    content: string | Uint8Array | null;
}

export interface TextSandboxFile extends BaseSandboxFile {
    type: 'text';
    content: string;
}

export interface BinarySandboxFile extends BaseSandboxFile {
    type: 'binary';
    content: Uint8Array | null;
}

export type SandboxFile = TextSandboxFile | BinarySandboxFile;

export type SandboxDirectory = {
    type: 'directory';
    path: string;
};
```

## Overview

File located at `packages/models/src/sandbox/files.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
