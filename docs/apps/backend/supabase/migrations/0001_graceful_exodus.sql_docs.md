# Documentation: 0001_graceful_exodus.sql

## File Metadata
- **Path**: `apps/backend/supabase/migrations/0001_graceful_exodus.sql`
- **Type**: SQL
- **Size**: 128 bytes
- **Lines**: 1

## Source Preview

```sql
ALTER TABLE "conversations" ENABLE ROW LEVEL SECURITY;--> statement-breakpoint
ALTER TABLE "messages" ENABLE ROW LEVEL SECURITY;
```

## Overview

File located at `apps/backend/supabase/migrations/0001_graceful_exodus.sql` in the Onlook repository.

---
**Generated**: 2025-11-15
