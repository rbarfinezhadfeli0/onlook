# Documentation: ids.ts

## File Metadata
- **Path**: `apps/web/preload/script/helpers/ids.ts`
- **Type**: TypeScript
- **Size**: 732 bytes
- **Lines**: 21

## Source Preview

```ts
import { EditorAttributes } from '@onlook/constants';
import { nanoid } from 'nanoid/non-secure';

export function getOrAssignDomId(node: HTMLElement): string {
    let domId = node.getAttribute(EditorAttributes.DATA_ONLOOK_DOM_ID);
    if (!domId) {
        domId = `odid-${nanoid()}`;
        node.setAttribute(EditorAttributes.DATA_ONLOOK_DOM_ID, domId);
    }
    return domId;
}

export const VALID_DATA_ATTR_CHARS = 'abcdefghijklmnopqrstuvwxyz0123456789-._:';

export function getOid(node: HTMLElement): string | null {
    return node.getAttribute(EditorAttributes.DATA_ONLOOK_ID);
}

export function getInstanceId(node: HTMLElement): string | null {
    return node.getAttribute(EditorAttributes.DATA_ONLOOK_INSTANCE_ID);
}
```

## Overview

File located at `apps/web/preload/script/helpers/ids.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
