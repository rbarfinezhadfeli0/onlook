# Documentation: user.ts

## File Metadata
- **Path**: `packages/db/src/schema/supabase/user.ts`
- **Type**: TypeScript
- **Size**: 410 bytes
- **Lines**: 12

## Source Preview

```ts
import { jsonb, pgSchema, text, timestamp, uuid } from 'drizzle-orm/pg-core';

export const authSchema = pgSchema('auth');

export const authUsers = authSchema.table('users', {
    id: uuid('id').primaryKey(),
    email: text('email').notNull(),
    emailConfirmedAt: timestamp('email_confirmed_at'),
    rawUserMetaData: jsonb('raw_user_meta_data'),
});

export type AuthUser = typeof authUsers.$inferSelect;
```

## Overview

File located at `packages/db/src/schema/supabase/user.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
