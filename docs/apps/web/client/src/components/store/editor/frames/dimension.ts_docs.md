# Documentation: dimension.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/frames/dimension.ts`
- **Type**: TypeScript
- **Size**: 405 bytes
- **Lines**: 16

## Source Preview

```ts
import type { Frame } from "@onlook/models";

export function roundDimensions(frame: Frame): Frame {
    return {
        ...frame,
        position: {
            x: Math.round(frame.position.x),
            y: Math.round(frame.position.y),
        },
        dimension: {
            width: Math.round(frame.dimension.width),
            height: Math.round(frame.dimension.height),
        },
    };
}
```

## Overview

File located at `apps/web/client/src/components/store/editor/frames/dimension.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
