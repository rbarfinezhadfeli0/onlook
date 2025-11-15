# Documentation: canvas.ts

## File Metadata
- **Path**: `packages/db/src/defaults/canvas.ts`
- **Type**: TypeScript
- **Size**: 237 bytes
- **Lines**: 9

## Source Preview

```ts
import type { Canvas as DbCanvas } from '@onlook/db';
import { v4 as uuidv4 } from 'uuid';

export const createDefaultCanvas = (projectId: string): DbCanvas => {
    return {
        id: uuidv4(),
        projectId: projectId,
    };
};
```

## Overview

File located at `packages/db/src/defaults/canvas.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
