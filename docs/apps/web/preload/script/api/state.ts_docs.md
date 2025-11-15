# Documentation: state.ts

## File Metadata
- **Path**: `apps/web/preload/script/api/state.ts`
- **Type**: TypeScript
- **Size**: 823 bytes
- **Lines**: 33

## Source Preview

```ts
import { penpalParent } from "..";

export function setFrameId(frameId: string) {
    (window as any)._onlookFrameId = frameId;
}

export function getFrameId(): string {
    const frameId = (window as any)._onlookFrameId;
    if (!frameId) {
        console.warn('Frame id not found');
        penpalParent?.getFrameId().then((id) => {
            setFrameId(id);
        });
        return '';
    }
    return frameId;
}

export function setBranchId(branchId: string) {
    (window as any)._onlookBranchId = branchId;
}

export function getBranchId(): string {
    const branchId = (window as any)._onlookBranchId;
    if (!branchId) {
        console.warn('Branch id not found');
        penpalParent?.getBranchId().then((id) => {
            setBranchId(id);
        });
        return '';
    }
    return branchId;
}
```

## Overview

File located at `apps/web/preload/script/api/state.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
