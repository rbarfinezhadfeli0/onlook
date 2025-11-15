# Documentation: query-client.ts

## File Metadata
- **Path**: `apps/web/client/src/trpc/query-client.ts`
- **Type**: TypeScript
- **Size**: 775 bytes
- **Lines**: 21

## Source Preview

```ts
import { defaultShouldDehydrateQuery, QueryClient } from '@tanstack/react-query';
import SuperJSON from 'superjson';

export const createQueryClient = () =>
    new QueryClient({
        defaultOptions: {
            queries: {
                // With SSR, we usually want to set some default staleTime
                // above 0 to avoid refetching immediately on the client
                staleTime: 30 * 1000,
            },
            dehydrate: {
                serializeData: SuperJSON.serialize,
                shouldDehydrateQuery: (query) =>
                    defaultShouldDehydrateQuery(query) || query.state.status === 'pending',
            },
            hydrate: {
                deserializeData: SuperJSON.deserialize,
            },
        },
    });
```

## Overview

File located at `apps/web/client/src/trpc/query-client.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
