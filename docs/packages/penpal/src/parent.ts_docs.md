# Documentation: parent.ts

## File Metadata
- **Path**: `packages/penpal/src/parent.ts`
- **Type**: TypeScript
- **Size**: 713 bytes
- **Lines**: 21

## Source Preview

```ts
import type { LayerNode } from '@onlook/models';

export type PenpalParentMethods = {
    getFrameId: () => string;
    getBranchId: () => string;
    onWindowMutated: (data: {
        added: Record<string, LayerNode>;
        removed: Record<string, LayerNode>;
    }) => void;
    onWindowResized: () => void;
    onDomProcessed: (data: { layerMap: Record<string, LayerNode>; rootNode: LayerNode }) => void;
};

// Parent methods should be treated as promises
export type PromisifiedPenpalParentMethods = {
    [K in keyof PenpalParentMethods]: (
        ...args: Parameters<PenpalParentMethods[K]>
    ) => Promise<ReturnType<PenpalParentMethods[K]>>;
};

export const PENPAL_PARENT_CHANNEL = 'PENPAL_PARENT';
```

## Overview

File located at `packages/penpal/src/parent.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
