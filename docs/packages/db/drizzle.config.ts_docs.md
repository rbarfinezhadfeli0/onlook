# Documentation: drizzle.config.ts

## File Metadata
- **Path**: `packages/db/drizzle.config.ts`
- **Type**: TypeScript
- **Size**: 504 bytes
- **Lines**: 18

## Source Preview

```ts
import { defineConfig } from 'drizzle-kit';

const DEFAULT_DATABASE_URL = 'postgresql://postgres:postgres@127.0.0.1:54322/postgres';

export default defineConfig({
    schema: './src/schema',
    out: '../../apps/backend/supabase/migrations',
    dialect: "postgresql",
    schemaFilter: ["public"],
    verbose: true,
    dbCredentials: {
        url: process.env.SUPABASE_DATABASE_URL ?? DEFAULT_DATABASE_URL,
    },
    entities: {
        roles: {
            provider: 'supabase'
        }
    }
});
```

## Overview

File located at `packages/db/drizzle.config.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
