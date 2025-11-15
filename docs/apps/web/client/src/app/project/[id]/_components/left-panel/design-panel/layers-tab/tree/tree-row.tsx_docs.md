# Documentation: tree-row.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/layers-tab/tree/tree-row.tsx`
- **Type**: TypeScript
- **Size**: 507 bytes
- **Lines**: 18

## Source Preview

```tsx
import type { LayerNode } from '@onlook/models/element';
import type { RefObject } from 'react';
import type { NodeApi } from 'react-arborist';

interface TreeRowProps {
    node: NodeApi<LayerNode>;
    innerRef: RefObject<HTMLDivElement>;
    attrs: Record<string, any>;
    children: React.ReactNode;
}

export const TreeRow = ({ innerRef, attrs, children }: TreeRowProps) => {
    return (
        <div ref={innerRef} {...attrs} className="outline-none">
            {children}
        </div>
    );
};
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/layers-tab/tree/tree-row.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
