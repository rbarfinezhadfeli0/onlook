# Documentation: proxy.ts

## File Metadata
- **Path**: `apps/web/client/src/proxy.ts`
- **Type**: TypeScript
- **Size**: 675 bytes
- **Lines**: 20

## Source Preview

```ts
import { updateSession } from '@/utils/supabase/middleware';
import { type NextRequest } from 'next/server';

export async function proxy(request: NextRequest) {
    // update user's auth session
    return await updateSession(request);
}

export const config = {
    matcher: [
        /*
         * Match all request paths except for the ones starting with:
         * - _next/static (static files)
         * - _next/image (image optimization files)
         * - favicon.ico (favicon file)
         * Feel free to modify this pattern to include more paths.
         */
        '/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
    ],
};
```

## Overview

File located at `apps/web/client/src/proxy.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
