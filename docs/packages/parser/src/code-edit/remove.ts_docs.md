# Documentation: remove.ts

## File Metadata
- **Path**: `packages/parser/src/code-edit/remove.ts`
- **Type**: TypeScript
- **Size**: 1308 bytes
- **Lines**: 45

## Source Preview

```ts
import type { CodeRemove } from '@onlook/models/actions';

import type { NodePath, T } from '../packages';
import { addKeyToElement, jsxFilter } from './helpers';

export function removeElementFromNode(path: NodePath<T.JSXElement>, element: CodeRemove): void {
    const parentPath = path.parentPath;

    if (!parentPath) {
        console.error('No parent path found');
        return;
    }

    const siblings = (parentPath.node as T.JSXElement).children?.filter(jsxFilter) || [];
    path.remove();

    siblings.forEach((sibling) => {
        addKeyToElement(sibling);
    });

    path.stop();
}

export function removeElementAtIndex(
    index: number,
    jsxElements: Array<T.JSXElement | T.JSXFragment>,
    children: T.Node[],
) {
    if (index >= 0 && index < jsxElements.length) {
        const elementToRemove = jsxElements[index];
        if (!elementToRemove) {
            console.error('Element to be removed not found');
            return;
        }
        const indexInChildren = children.indexOf(elementToRemove);

        if (indexInChildren !== -1) {
            children.splice(indexInChildren, 1);
        } else {
            console.error('Element to be removed not found in children');
        }
    } else {
        console.error('Invalid element index for removal');
    }
}
```

## Overview

File located at `packages/parser/src/code-edit/remove.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
