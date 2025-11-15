# Documentation: 0005_short_lila_cheney.sql

## File Metadata
- **Path**: `apps/backend/supabase/migrations/0005_short_lila_cheney.sql`
- **Type**: SQL
- **Size**: 419 bytes
- **Lines**: 3

## Source Preview

```sql
ALTER TABLE "project_invitations" DROP COLUMN IF EXISTS "status";--> statement-breakpoint
ALTER TABLE "project_invitations" DROP CONSTRAINT IF EXISTS "project_invitations_invitee_email_project_id_unique";
ALTER TABLE "project_invitations" ADD CONSTRAINT "project_invitations_invitee_email_project_id_unique" UNIQUE("invitee_email","project_id");--> statement-breakpoint
DROP TYPE IF EXISTS "public"."invitation_status";
```

## Overview

File located at `apps/backend/supabase/migrations/0005_short_lila_cheney.sql` in the Onlook repository.

---
**Generated**: 2025-11-15
