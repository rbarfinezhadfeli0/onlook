# Documentation: types.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/frame-events/types.ts`
- **Type**: TypeScript
- **Size**: 421 bytes
- **Lines**: 17

## Source Preview

```ts
import type { LayerNode } from '@onlook/models';

export interface WindowMutatedData {
    added: Record<string, LayerNode>;
    removed: Record<string, LayerNode>;
}

export interface DomProcessedData {
    layerMap: Record<string, LayerNode>;
    rootNode: LayerNode;
}

export interface WindowResizedData {}

export type AutonomousEventData = 
    | WindowMutatedData 
    | DomProcessedData 
    | WindowResizedData; 
```

## Overview

File located at `apps/web/client/src/components/store/editor/frame-events/types.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
