# Documentation: update.ts

## File Metadata
- **Path**: `apps/web/preload/script/api/style/update.ts`
- **Type**: TypeScript
- **Size**: 370 bytes
- **Lines**: 8

## Source Preview

```ts
import type { Change, DomElement, StyleChange } from "@onlook/models";
import { getElementByDomId } from "../elements";
import { cssManager } from "./css-manager";

export function updateStyle(domId: string, change: Change<Record<string, StyleChange>>): DomElement | null {
    cssManager.updateStyle(domId, change.updated);
    return getElementByDomId(domId, true);
}
```

## Overview

File located at `apps/web/preload/script/api/style/update.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
