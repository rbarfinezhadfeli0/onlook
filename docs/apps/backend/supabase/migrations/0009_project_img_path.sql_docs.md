# Documentation: 0009_project_img_path.sql

## File Metadata
- **Path**: `apps/backend/supabase/migrations/0009_project_img_path.sql`
- **Type**: SQL
- **Size**: 527 bytes
- **Lines**: 6

## Source Preview

```sql
ALTER TABLE "projects" DROP COLUMN IF EXISTS "preview_img_url";--> statement-breakpoint
ALTER TABLE "projects" DROP COLUMN IF EXISTS "preview_img_path";--> statement-breakpoint
ALTER TABLE "projects" DROP COLUMN IF EXISTS "preview_img_bucket";--> statement-breakpoint

ALTER TABLE "projects" ADD COLUMN "preview_img_url" varchar;--> statement-breakpoint
ALTER TABLE "projects" ADD COLUMN "preview_img_path" varchar;--> statement-breakpoint
ALTER TABLE "projects" ADD COLUMN "preview_img_bucket" varchar;--> statement-breakpoint
```

## Overview

File located at `apps/backend/supabase/migrations/0009_project_img_path.sql` in the Onlook repository.

---
**Generated**: 2025-11-15
