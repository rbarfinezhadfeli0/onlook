# Documentation: 0019_abandoned_psylocke.sql

## File Metadata
- **Path**: `apps/backend/supabase/migrations/0019_abandoned_psylocke.sql`
- **Type**: SQL
- **Size**: 140 bytes
- **Lines**: 1

## Source Preview

```sql
ALTER TYPE "public"."message_role" ADD VALUE 'system';--> statement-breakpoint
ALTER TABLE "users" ADD COLUMN "github_installation_id" text;
```

## Overview

File located at `apps/backend/supabase/migrations/0019_abandoned_psylocke.sql` in the Onlook repository.

---
**Generated**: 2025-11-15
