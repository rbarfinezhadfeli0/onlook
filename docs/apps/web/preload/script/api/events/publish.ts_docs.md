# Documentation: publish.ts

## File Metadata
- **Path**: `apps/web/preload/script/api/events/publish.ts`
- **Type**: TypeScript
- **Size**: 367 bytes
- **Lines**: 12

## Source Preview

```ts
import { penpalParent } from '../..';

export function publishDomProcessed(layerMap: Map<string, any>, rootNode: any) {
    if (!penpalParent) return;
    
    penpalParent.onDomProcessed({
        layerMap: Object.fromEntries(layerMap),
        rootNode
    }).catch((error: Error) => {
        console.error('Failed to send DOM processed event:', error);
    });
}
```

## Overview

File located at `apps/web/preload/script/api/events/publish.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
