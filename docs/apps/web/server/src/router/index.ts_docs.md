# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/server/src/router/index.ts`
- **Type**: TypeScript
- **Size**: 192 bytes
- **Lines**: 7

## Source Preview

```ts
import { sandboxRouter } from './routes/sandbox';
import { router } from './trpc';

export const appRouter = router({
    sandbox: sandboxRouter,
});

export type AppRouter = typeof appRouter;
```

## Overview

File located at `apps/web/server/src/router/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
