# Documentation: frame.ts

## File Metadata
- **Path**: `packages/models/src/project/frame.ts`
- **Type**: TypeScript
- **Size**: 502 bytes
- **Lines**: 25

## Source Preview

```ts
import { Orientation, Theme } from '@onlook/constants';
import type { RectDimension, RectPosition } from './rect';

export interface Frame {
    // IDs
    id: string;
    branchId: string;
    canvasId: string;

    // display data
    position: RectPosition;
    dimension: RectDimension;

    // content
    url: string;
}

export interface WindowMetadata {
    orientation: Orientation;
    aspectRatioLocked: boolean;
    device: string;
    theme: Theme;
    width: number;
    height: number;
}
```

## Overview

File located at `packages/models/src/project/frame.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
