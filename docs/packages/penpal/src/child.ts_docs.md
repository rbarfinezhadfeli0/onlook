# Documentation: child.ts

## File Metadata
- **Path**: `packages/penpal/src/child.ts`
- **Type**: TypeScript
- **Size**: 454 bytes
- **Lines**: 12

## Source Preview

```ts
import type { PenpalChildMethods as PenpalChildMethodsType } from '@onlook/web-preload/script/api';

// Preload methods should be treated as promises
export type PromisifiedPendpalChildMethods = {
    [K in keyof PenpalChildMethods]: (
        ...args: Parameters<PenpalChildMethods[K]>
    ) => Promise<ReturnType<PenpalChildMethods[K]>>;
};

export type PenpalChildMethods = PenpalChildMethodsType;

export const PENPAL_CHILD_CHANNEL = 'PENPAL_CHILD';
```

## Overview

File located at `packages/penpal/src/child.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
