# Documentation: providers.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/providers.tsx`
- **Type**: TypeScript
- **Size**: 759 bytes
- **Lines**: 26

## Source Preview

```tsx
'use client';

import { EditorEngineProvider } from '@/components/store/editor';
import { HostingProvider } from '@/components/store/hosting';
import type { Branch, Project } from '@onlook/models';
import { DndProvider } from 'react-dnd';
import { HTML5Backend } from 'react-dnd-html5-backend';

export const ProjectProviders = ({
    children,
    project,
    branches
}: {
    children: React.ReactNode,
    project: Project,
    branches: Branch[]
}) => {
    return (
        <DndProvider backend={HTML5Backend}>
            <EditorEngineProvider project={project} branches={branches}>
                <HostingProvider>
                    {children}
                </HostingProvider>
            </EditorEngineProvider>
        </DndProvider>
    );
};
```

## Overview

File located at `apps/web/client/src/app/project/[id]/providers.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
