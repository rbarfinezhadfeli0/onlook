# Documentation: target.ts

## File Metadata
- **Path**: `packages/models/src/actions/target.ts`
- **Type**: TypeScript
- **Size**: 339 bytes
- **Lines**: 17

## Source Preview

```ts
import type { StyleChange } from '../style';

export type Change<T> = {
    updated: T;
    original: T;
};

export interface ActionTarget {
    domId: string;
    oid: string | null;
    frameId: string;
    branchId: string;
}

export interface StyleActionTarget extends ActionTarget {
    change: Change<Record<string, StyleChange>>;
}
```

## Overview

File located at `packages/models/src/actions/target.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
