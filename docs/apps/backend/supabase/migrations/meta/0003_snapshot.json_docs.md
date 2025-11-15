# Documentation: 0003_snapshot.json

## File Metadata
- **Path**: `apps/backend/supabase/migrations/meta/0003_snapshot.json`
- **Type**: JSON
- **Size**: 15284 bytes
- **Lines**: 616

## Source Preview

```json
{
  "id": "518e58bf-052b-4c2c-8095-3fa357233432",
  "prevId": "cf650e40-2b28-43b0-bfcd-fdd3603f7f88",
  "version": "7",
  "dialect": "postgresql",
  "tables": {
    "public.canvas": {
      "name": "canvas",
      "schema": "",
      "columns": {
        "id": {
          "name": "id",
          "type": "uuid",
          "primaryKey": true,
          "notNull": true,
          "default": "gen_random_uuid()"
        },
        "project_id": {
          "name": "project_id",
          "type": "uuid",
          "primaryKey": false,
          "notNull": true
        }
      },
      "indexes": {},
      "foreignKeys": {
        "canvas_project_id_projects_id_fk": {
          "name": "canvas_project_id_projects_id_fk",
          "tableFrom": "canvas",
          "tableTo": "projects",
          "columnsFrom": [
            "project_id"
          ],
          "columnsTo": [
            "id"
          ],
          "onDelete": "cascade",
          "onUpdate": "cascade"
        }
      },
      "compositePrimaryKeys": {},
      "uniqueConstraints": {},
      "policies": {},
      "checkConstraints": {},
      "isRLSEnabled": true
    },
    "public.frames": {
      "name": "frames",
      "schema": "",
      "columns": {
        "id": {
          "name": "id",
          "type": "uuid",
          "primaryKey": true,
          "notNull": true,
          "default": "gen_random_uuid()"
        },
        "canvas_id": {
          "name": "canvas_id",
          "type": "uuid",
          "primaryKey": false,
          "notNull": true
        },
        "type": {
          "name": "type",
          "type": "frame_type",
          "primaryKey": false,
          "notNull": true
        },
        "url": {
          "name": "url",
          "type": "varchar",
          "primaryKey": false,
          "notNull": true
        },
        "x": {
          "name": "x",
          "type": "numeric",
          "primaryKey": false,
          "notNull": true
        },
        "y": {
          "name": "y",
          "type": "numeric",
          "primaryKey": false,
          "notNull": true
        },
        "width": {
          "name": "width",
          "type": "numeric",
          "primaryKey": false,
          "notNull": true
        },
        "height": {
          "name": "height",
          "type": "numeric",
          "primaryKey": false,
          "notNull": true
        }
      },
```

## Overview

File located at `apps/backend/supabase/migrations/meta/0003_snapshot.json` in the Onlook repository.

---
**Generated**: 2025-11-15
