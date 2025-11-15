# Documentation: types.ts

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/shared/types.ts`
- **Type**: TypeScript
- **Size**: 581 bytes
- **Lines**: 25

## Source Preview

```ts
export interface EditorFile {
    path: string;
    type: 'text' | 'binary';
    content: string | Uint8Array;
    originalHash: string | null;
}

export interface TextEditorFile extends EditorFile {
    type: 'text';
    content: string;
    originalHash: string;
}

// Readonly, no need to dirty or saved content
export interface BinaryEditorFile extends EditorFile {
    type: 'binary';
    content: Uint8Array;
    originalHash: null;
}

export interface HighlightRange {
    startLineNumber: number;
    startColumn: number;
    endLineNumber: number;
    endColumn: number;
}
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/shared/types.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
