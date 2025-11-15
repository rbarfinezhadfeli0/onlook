# Documentation: server.ts

## File Metadata
- **Path**: `apps/web/client/src/trpc/server.ts`
- **Type**: TypeScript
- **Size**: 902 bytes
- **Lines**: 29

## Source Preview

```ts
import 'server-only';

import { createHydrationHelpers } from '@trpc/react-query/rsc';
import { headers } from 'next/headers';
import { cache } from 'react';
import { createCaller, type AppRouter } from '~/server/api/root';
import { createTRPCContext } from '~/server/api/trpc';
import { createQueryClient } from './query-client';

/**
 * This wraps the `createTRPCContext` helper and provides the required context for the tRPC API when
 * handling a tRPC call from a React Server Component.
 */
const createContext = cache(async () => {
    const heads = new Headers(await headers());
    heads.set('x-trpc-source', 'rsc');

    return createTRPCContext({
        headers: heads,
    });
});

const getQueryClient = cache(createQueryClient);
const caller = createCaller(createContext);

export const { trpc: api, HydrateClient } = createHydrationHelpers<AppRouter>(
    caller,
    getQueryClient,
);
```

## Overview

File located at `apps/web/client/src/trpc/server.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
