# Documentation: helpers.ts

## File Metadata
- **Path**: `packages/growth/src/helpers.ts`
- **Type**: TypeScript
- **Size**: 425 bytes
- **Lines**: 17

## Source Preview

```ts
export const getLayoutPath = async (
    projectPath: string,
    fileExists: (path: string) => Promise<boolean>,
) => {
    const possibleLayoutPaths = [
        `${projectPath}/src/app/layout.tsx`,
        `${projectPath}/app/layout.tsx`,
    ];

    for (const path of possibleLayoutPaths) {
        const exists = await fileExists(path);
        if (exists) {
            return path;
        }
    }
    return null;
};
```

## Overview

File located at `packages/growth/src/helpers.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
