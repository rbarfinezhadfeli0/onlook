# Documentation: 0014_snapshot.json

## File Metadata
- **Path**: `apps/backend/supabase/migrations/meta/0014_snapshot.json`
- **Type**: JSON
- **Size**: 47929 bytes
- **Lines**: 1846

## Source Preview

```json
{
  "id": "00708cb9-76b7-47b9-ba22-6bf72b1b872d",
  "prevId": "ee92d761-f1e2-4588-a659-34e2f8c57e5a",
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

File located at `apps/backend/supabase/migrations/meta/0014_snapshot.json` in the Onlook repository.

---
**Generated**: 2025-11-15
