# Documentation: types.ts

## File Metadata
- **Path**: `apps/web/client/src/app/projects/types.ts`
- **Type**: TypeScript
- **Size**: 634 bytes
- **Lines**: 28

## Source Preview

```ts
export enum ProcessedFileType {
    BINARY = 'binary',
    TEXT = 'text',
}

interface BaseProcessedFile {
    path: string;
    content: string | ArrayBuffer;
    type: ProcessedFileType;
}

export interface BinaryProcessedFile extends BaseProcessedFile {
    type: ProcessedFileType.BINARY;
    content: ArrayBuffer;
}

export interface TextProcessedFile extends BaseProcessedFile {
    type: ProcessedFileType.TEXT;
    content: string;
}

export type ProcessedFile = BinaryProcessedFile | TextProcessedFile;

export interface NextJsProjectValidation {
    isValid: boolean;
    routerType?: 'app' | 'pages';
    error?: string;
}
```

## Overview

File located at `apps/web/client/src/app/projects/types.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
