# Documentation: context.ts

## File Metadata
- **Path**: `apps/web/server/src/router/context.ts`
- **Type**: TypeScript
- **Size**: 383 bytes
- **Lines**: 12

## Source Preview

```ts
import type { CreateFastifyContextOptions } from '@trpc/server/adapters/fastify';

export interface User {
    name: string[] | string;
}

export function createContext({ req, res }: CreateFastifyContextOptions) {
    const user: User = { name: req.headers.username ?? 'anonymous' };

    return { req, res, user };
}

export type Context = Awaited<ReturnType<typeof createContext>>;
```

## Overview

File located at `apps/web/server/src/router/context.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
