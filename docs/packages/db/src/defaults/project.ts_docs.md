# Documentation: project.ts

## File Metadata
- **Path**: `packages/db/src/defaults/project.ts`
- **Type**: TypeScript
- **Size**: 648 bytes
- **Lines**: 25

## Source Preview

```ts
import type { Project as DbProject } from '@onlook/db';
import { v4 as uuidv4 } from 'uuid';

export const createDefaultProject = ({
    overrides = {},
}: {
    overrides?: Partial<DbProject>
}): DbProject => {
    return {
        id: uuidv4(),
        name: 'New Project',
        description: 'Your new project',
        tags: [],
        createdAt: new Date(),
        updatedAt: new Date(),
        previewImgUrl: null,
        previewImgPath: null,
        previewImgBucket: null,
        updatedPreviewImgAt: null,
        ...overrides,

        // deprecated
        sandboxId: null,
        sandboxUrl: null,
    } satisfies DbProject;
};
```

## Overview

File located at `packages/db/src/defaults/project.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
