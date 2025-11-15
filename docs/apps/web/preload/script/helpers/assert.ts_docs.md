# Documentation: assert.ts

## File Metadata
- **Path**: `apps/web/preload/script/helpers/assert.ts`
- **Type**: TypeScript
- **Size**: 121 bytes
- **Lines**: 3

## Source Preview

```ts
export function assertNever(n: never): never {
    throw new Error(`Expected \`never\`, found: ${JSON.stringify(n)}`);
}
```

## Overview

File located at `apps/web/preload/script/helpers/assert.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
