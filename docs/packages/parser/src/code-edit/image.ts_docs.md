# Documentation: image.ts

## File Metadata
- **Path**: `packages/parser/src/code-edit/image.ts`
- **Type**: TypeScript
- **Size**: 871 bytes
- **Lines**: 23

## Source Preview

```ts
import type { CodeInsertImage, CodeRemoveImage } from '@onlook/models/actions';
import { DefaultSettings } from '@onlook/constants';

import type { NodePath, T } from '../packages';
import { addClassToNode } from './style';

export function insertImageToNode(path: NodePath<T.JSXElement>, action: CodeInsertImage): void {
    const imageName = writeImageToFile(action);
    if (!imageName) {
        console.error('Failed to write image to file');
        return;
    }
    const url = imageName.replace(new RegExp(`^${DefaultSettings.IMAGE_FOLDER}\/`), '');
    const backgroundClass = `bg-[url(/${url})]`;
    addClassToNode(path.node, backgroundClass);
}

function writeImageToFile(action: CodeInsertImage): string | null {
    // TODO: Implement
    return null;
}

export function removeImageFromNode(path: NodePath<T.JSXElement>, action: CodeRemoveImage): void { }
```

## Overview

File located at `packages/parser/src/code-edit/image.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
