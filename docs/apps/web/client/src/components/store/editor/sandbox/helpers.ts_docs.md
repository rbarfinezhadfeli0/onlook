# Documentation: helpers.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/sandbox/helpers.ts`
- **Type**: TypeScript
- **Size**: 304 bytes
- **Lines**: 9

## Source Preview

```ts
import path from 'path';

const SANDBOX_ROOT = '/project/sandbox';

export function normalizePath(p: string): string {
    let abs = path.isAbsolute(p) ? p : path.join(SANDBOX_ROOT, p);
    let relative = path.relative(SANDBOX_ROOT, abs);
    return relative.replace(/\\/g, '/'); // Always POSIX style
}
```

## Overview

File located at `apps/web/client/src/components/store/editor/sandbox/helpers.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
