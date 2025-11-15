# Documentation: 0017_snapshot.json

## File Metadata
- **Path**: `apps/backend/supabase/migrations/meta/0017_snapshot.json`
- **Type**: JSON
- **Size**: 57959 bytes
- **Lines**: 2227

## Source Preview

```json
{
  "id": "c208e744-6364-4488-bf96-d462f35ea5d1",
  "prevId": "9c200d7a-5f78-47db-a99d-02e6e0a9c11f",
  "version": "7",
  "dialect": "postgresql",
  "tables": {
    "public.custom_domains": {
      "name": "custom_domains",
      "schema": "",
      "columns": {
        "id": {
          "name": "id",
          "type": "uuid",
          "primaryKey": true,
          "notNull": true,
          "default": "gen_random_uuid()"
        },
        "apex_domain": {
          "name": "apex_domain",
          "type": "text",
          "primaryKey": false,
          "notNull": true
        },
        "verified": {
          "name": "verified",
          "type": "boolean",
          "primaryKey": false,
          "notNull": true,
          "default": false
        },
        "created_at": {
          "name": "created_at",
          "type": "timestamp with time zone",
          "primaryKey": false,
          "notNull": true,
          "default": "now()"
        },
        "updated_at": {
          "name": "updated_at",
          "type": "timestamp with time zone",
          "primaryKey": false,
          "notNull": true,
          "default": "now()"
        }
      },
      "indexes": {},
      "foreignKeys": {},
      "compositePrimaryKeys": {},
      "uniqueConstraints": {
        "custom_domains_apex_domain_unique": {
          "name": "custom_domains_apex_domain_unique",
          "nullsNotDistinct": false,
          "columns": [
            "apex_domain"
          ]
        }
      },
      "policies": {},
      "checkConstraints": {},
      "isRLSEnabled": true
    },
    "public.project_custom_domains": {
      "name": "project_custom_domains",
      "schema": "",
      "columns": {
        "full_domain": {
          "name": "full_domain",
          "type": "text",
          "primaryKey": false,
          "notNull": true
        },
        "custom_domain_id": {
          "name": "custom_domain_id",
          "type": "uuid",
          "primaryKey": false,
          "notNull": true
        },
        "project_id": {
          "name": "project_id",
          "type": "uuid",
          "primaryKey": false,
          "notNull": true
        },
        "created_at": {
          "name": "created_at",
          "type": "timestamp with time zone",
          "primaryKey": false,
          "notNull": true,
          "default": "now()"
        },
        "updated_at": {
          "name": "updated_at",
          "type": "timestamp with time zone",
          "primaryKey": false,
          "notNull": true,
          "default": "now()"
        },
        "status": {
          "name": "status",
          "type": "project_custom_domain_status",
```

## Overview

File located at `apps/backend/supabase/migrations/meta/0017_snapshot.json` in the Onlook repository.

---
**Generated**: 2025-11-15
