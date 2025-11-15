# Documentation: insert.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/rect/insert.tsx`
- **Type**: TypeScript
- **Size**: 332 bytes
- **Lines**: 14

## Source Preview

```tsx
import type { RectDimensions } from '@onlook/models';
import React from 'react';
import { BaseRect } from './base';

interface InsertRectProps {
    rect: RectDimensions | null;
}

export const InsertRect: React.FC<InsertRectProps> = ({ rect }) => {
    if (!rect) {
        return null;
    }
    return <BaseRect {...rect} />;
};
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/rect/insert.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
