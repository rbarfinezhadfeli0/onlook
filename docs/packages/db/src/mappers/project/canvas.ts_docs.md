# Documentation: canvas.ts

## File Metadata
- **Path**: `packages/db/src/mappers/project/canvas.ts`
- **Type**: TypeScript
- **Size**: 696 bytes
- **Lines**: 24

## Source Preview

```ts
import type { Canvas } from '@onlook/models';
import type { UserCanvas as DbUserCanvas } from '../../schema';

export const fromDbCanvas = (dbUserCanvas: DbUserCanvas): Canvas => {
    return {
        id: dbUserCanvas.canvasId,
        scale: Number(dbUserCanvas.scale),
        position: {
            x: Number(dbUserCanvas.x),
            y: Number(dbUserCanvas.y),
        },
        userId: dbUserCanvas.userId,
    };
};

export const toDbCanvas = (canvas: Canvas): DbUserCanvas => {
    return {
        scale: canvas.scale.toString(),
        x: canvas.position.x.toString(),
        y: canvas.position.y.toString(),
        canvasId: canvas.id,
        userId: canvas.userId,
    };
};
```

## Overview

File located at `packages/db/src/mappers/project/canvas.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
