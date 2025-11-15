# Documentation: 0012_file-transfer-bucket.sql

## File Metadata
- **Path**: `apps/backend/supabase/migrations/0012_file-transfer-bucket.sql`
- **Type**: SQL
- **Size**: 1144 bytes
- **Lines**: 31

## Source Preview

```sql
delete from storage.objects where bucket_id = 'file_transfer';
delete from storage.buckets where id = 'file_transfer';

insert into storage.buckets
  (id, name, public)
values
  ('file_transfer', 'file_transfer', false);

-- Allow authenticated users to select only their own files from file_transfer
drop policy if exists "file_transfer_select_policy" on storage.objects;

create policy "file_transfer_select_policy"
on storage.objects for select to authenticated using (
    bucket_id = 'file_transfer' AND auth.uid() = owner
);

-- Allow authenticated users to insert into file_transfer with their user ID as owner
drop policy if exists "file_transfer_insert_policy" on storage.objects;

create policy "file_transfer_insert_policy"
on storage.objects for insert to authenticated with check (
    bucket_id = 'file_transfer' AND auth.uid() = owner
);

-- Allow authenticated users to delete only their own files
drop policy if exists "file_transfer_delete_policy" on storage.objects;

create policy "file_transfer_delete_policy"
on storage.objects for delete to authenticated using (
    bucket_id = 'file_transfer' AND auth.uid() = owner
);
```

## Overview

File located at `apps/backend/supabase/migrations/0012_file-transfer-bucket.sql` in the Onlook repository.

---
**Generated**: 2025-11-15
