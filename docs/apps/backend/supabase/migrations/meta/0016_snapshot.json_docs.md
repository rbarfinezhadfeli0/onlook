# Documentation: 0016_snapshot.json

## File Metadata
- **Path**: `apps/backend/supabase/migrations/meta/0016_snapshot.json`
- **Type**: JSON
- **Size**: 55095 bytes
- **Lines**: 2113

## Source Preview

```json
{
  "id": "9c200d7a-5f78-47db-a99d-02e6e0a9c11f",
  "prevId": "65e43a14-1d2e-491f-adf1-c073e34f71c8",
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

File located at `apps/backend/supabase/migrations/meta/0016_snapshot.json` in the Onlook repository.

---
**Generated**: 2025-11-15
