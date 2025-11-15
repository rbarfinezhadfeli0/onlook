# Documentation: initials.ts

## File Metadata
- **Path**: `packages/utility/src/initials.ts`
- **Type**: TypeScript
- **Size**: 164 bytes
- **Lines**: 7

## Source Preview

```ts
export const getInitials = (name: string) => {
    return name
        ?.split(' ')
        ?.map((word) => word[0])
        ?.join('')
        ?.toUpperCase();
};
```

## Overview

File located at `packages/utility/src/initials.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
