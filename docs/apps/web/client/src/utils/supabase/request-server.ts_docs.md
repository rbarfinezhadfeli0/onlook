# Documentation: request-server.ts

## File Metadata
- **Path**: `apps/web/client/src/utils/supabase/request-server.ts`
- **Type**: TypeScript
- **Size**: 593 bytes
- **Lines**: 19

## Source Preview

```ts
import { env } from "@/env";
import { createServerClient } from "@supabase/ssr";
import { type NextRequest } from "next/server";

export async function createClient(request: NextRequest) {
    // Create a server's supabase client with newly configured cookie,
    // which could be used to maintain user's session
    return createServerClient(
        env.NEXT_PUBLIC_SUPABASE_URL,
        env.NEXT_PUBLIC_SUPABASE_ANON_KEY,
        {
            cookies: {
                getAll() {
                    return request.cookies.getAll();
                },
            },
        },
    );
}
```

## Overview

File located at `apps/web/client/src/utils/supabase/request-server.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
