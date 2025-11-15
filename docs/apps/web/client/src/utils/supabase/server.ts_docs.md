# Documentation: server.ts

## File Metadata
- **Path**: `apps/web/client/src/utils/supabase/server.ts`
- **Type**: TypeScript
- **Size**: 1114 bytes
- **Lines**: 32

## Source Preview

```ts
import { env } from '@/env';
import { createServerClient } from '@supabase/ssr';
import { cookies } from 'next/headers';

export async function createClient() {
    const cookieStore = await cookies();

    // Create a server's supabase client with newly configured cookie,
    // which could be used to maintain user's session
    return createServerClient(
        env.NEXT_PUBLIC_SUPABASE_URL,
        env.NEXT_PUBLIC_SUPABASE_ANON_KEY,
        {
            cookies: {
                getAll() {
                    return cookieStore.getAll();
                },
                setAll(cookiesToSet) {
                    try {
                        cookiesToSet.forEach(({ name, value, options }) =>
                            cookieStore.set(name, value, options),
                        );
                    } catch {
                        // The `setAll` method was called from a Server Component.
                        // This can be ignored if you have middleware refreshing
                        // user sessions.
                    }
                },
            },
        },
    );
}
```

## Overview

File located at `apps/web/client/src/utils/supabase/server.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
