# Documentation: trpc.ts

## File Metadata
- **Path**: `apps/web/server/src/router/trpc.ts`
- **Type**: TypeScript
- **Size**: 335 bytes
- **Lines**: 12

## Source Preview

```ts
import { initTRPC } from '@trpc/server';
import superjson from 'superjson';
import type { Context } from './context';

const t = initTRPC.context<Context>().create({
    transformer: superjson,
    errorFormatter({ shape }) {
        return shape;
    },
});

export const router = t.router;
export const publicProcedure = t.procedure;
```

## Overview

File located at `apps/web/server/src/router/trpc.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
