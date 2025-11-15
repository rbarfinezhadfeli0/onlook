# Documentation: user-canvas.ts

## File Metadata
- **Path**: `packages/db/src/defaults/user-canvas.ts`
- **Type**: TypeScript
- **Size**: 484 bytes
- **Lines**: 13

## Source Preview

```ts
import { DefaultSettings } from '@onlook/constants';
import type { UserCanvas as DbUserCanvas } from '@onlook/db';

export const createDefaultUserCanvas = (userId: string, canvasId: string, overrides: Partial<DbUserCanvas> = {}): DbUserCanvas => {
    return {
        userId,
        canvasId,
        scale: DefaultSettings.SCALE.toString(),
        x: DefaultSettings.PAN_POSITION.x.toString(),
        y: DefaultSettings.PAN_POSITION.y.toString(),
        ...overrides,
    };
};
```

## Overview

File located at `packages/db/src/defaults/user-canvas.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
