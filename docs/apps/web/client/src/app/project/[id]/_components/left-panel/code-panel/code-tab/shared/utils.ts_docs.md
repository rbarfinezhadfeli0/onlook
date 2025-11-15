# Documentation: utils.ts

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/shared/utils.ts`
- **Type**: TypeScript
- **Size**: 573 bytes
- **Lines**: 16

## Source Preview

```ts
import { hashContent } from '@/services/sync-engine/sync-engine';
import type { EditorFile, TextEditorFile } from './types';

// Check if file content differs from original
export async function isDirty(file: EditorFile): Promise<boolean> {
    if (file.type === 'binary') {
        return false; // Binary files are never considered dirty
    }

    if (file.type === 'text') {
        const textFile = file as TextEditorFile;
        const currentHash = await hashContent(textFile.content);
        return currentHash !== textFile.originalHash;
    }

    return false;
}
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/shared/utils.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
