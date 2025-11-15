# Documentation: admin.ts

## File Metadata
- **Path**: `apps/web/client/src/utils/supabase/admin.ts`
- **Type**: TypeScript
- **Size**: 559 bytes
- **Lines**: 20

## Source Preview

```ts
import { env } from '@/env';
import { createClient } from '@supabase/supabase-js';

/**
 * Admin Supabase client with service role key
 * This client has full access to the database and can bypass RLS policies
 * Use with extreme caution and only in admin procedures
 */
export const createAdminClient = () => {
    return createClient(
        env.NEXT_PUBLIC_SUPABASE_URL,
        env.SUPABASE_SERVICE_ROLE_KEY,
        {
            auth: {
                autoRefreshToken: false,
                persistSession: false,
            },
        }
    );
};
```

## Overview

File located at `apps/web/client/src/utils/supabase/admin.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
