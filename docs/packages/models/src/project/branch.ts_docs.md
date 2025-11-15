# Documentation: branch.ts

## File Metadata
- **Path**: `packages/models/src/project/branch.ts`
- **Type**: TypeScript
- **Size**: 347 bytes
- **Lines**: 17

## Source Preview

```ts
export interface Branch {
    id: string;
    projectId: string;
    name: string;
    description: string | null;
    createdAt: Date;
    updatedAt: Date;
    isDefault: boolean;
    git: {
        branch: string | null;
        commitSha: string | null;
        repoUrl: string | null;
    } | null;
    sandbox: {
        id: string;
    };
}
```

## Overview

File located at `packages/models/src/project/branch.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
