# Documentation: image.ts

## File Metadata
- **Path**: `apps/web/preload/script/api/elements/dom/image.ts`
- **Type**: TypeScript
- **Size**: 452 bytes
- **Lines**: 14

## Source Preview

```ts
import { StyleChangeType } from '@onlook/models/style';
import { cssManager } from '../../style';

export function insertImage(domId: string, image: string) {
    cssManager.updateStyle(domId, {
        backgroundImage: { value: `url(${image})`, type: StyleChangeType.Value },
    });
}

export function removeImage(domId: string) {
    cssManager.updateStyle(domId, {
        backgroundImage: { value: 'none', type: StyleChangeType.Value },
    });
}
```

## Overview

File located at `apps/web/preload/script/api/elements/dom/image.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
