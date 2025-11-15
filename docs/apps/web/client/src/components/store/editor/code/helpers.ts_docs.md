# Documentation: helpers.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/code/helpers.ts`
- **Type**: TypeScript
- **Size**: 584 bytes
- **Lines**: 21

## Source Preview

```ts
import type { CodeDiffRequest } from '@onlook/models/code';

export async function getOrCreateCodeDiffRequest(
    oid: string,
    branchId: string,
    oidToCodeChange: Map<string, CodeDiffRequest>,
): Promise<CodeDiffRequest> {
    let diffRequest = oidToCodeChange.get(oid);
    if (!diffRequest) {
        diffRequest = {
            oid,
            branchId,
            structureChanges: [],
            attributes: {},
            textContent: null,
            overrideClasses: null,
        };
        oidToCodeChange.set(oid, diffRequest);
    }
    return diffRequest;
}
```

## Overview

File located at `apps/web/client/src/components/store/editor/code/helpers.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
