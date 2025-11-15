# Documentation: client.ts

## File Metadata
- **Path**: `packages/db/src/client.ts`
- **Type**: TypeScript
- **Size**: 587 bytes
- **Lines**: 16

## Source Preview

```ts
import * as schema from '@onlook/db/src/schema';
import { drizzle } from 'drizzle-orm/postgres-js';
import postgres from 'postgres';

/**
 * Cache the database connection in development. This avoids creating a new connection on every HMR
 * update.
 */
const globalForDb = globalThis as unknown as {
    conn: postgres.Sql | undefined;
};

const conn = globalForDb.conn ?? postgres(process.env.SUPABASE_DATABASE_URL!, { prepare: false });
if (process.env.NODE_ENV !== 'production') globalForDb.conn = conn;

export const db = drizzle(conn, { schema });
export type DrizzleDb = typeof db;
```

## Overview

File located at `packages/db/src/client.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
