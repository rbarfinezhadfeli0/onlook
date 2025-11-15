# Documentation: hover.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/rect/hover.tsx`
- **Type**: TypeScript
- **Size**: 411 bytes
- **Lines**: 15

## Source Preview

```tsx
import type { RectDimensions } from '@onlook/models';
import React from 'react';
import { BaseRect } from './base';

interface HoverRectProps {
    rect: RectDimensions | null;
    isComponent?: boolean;
}

export const HoverRect: React.FC<HoverRectProps> = ({ rect, isComponent }) => {
    if (!rect) {
        return null;
    }
    return <BaseRect {...rect} isComponent={isComponent} strokeWidth={1} />;
};
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/rect/hover.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
