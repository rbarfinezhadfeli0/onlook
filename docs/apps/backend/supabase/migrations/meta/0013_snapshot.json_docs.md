# Documentation: 0013_snapshot.json

## File Metadata
- **Path**: `apps/backend/supabase/migrations/meta/0013_snapshot.json`
- **Type**: JSON
- **Size**: 47447 bytes
- **Lines**: 1832

## Source Preview

```json
{
  "id": "ee92d761-f1e2-4588-a659-34e2f8c57e5a",
  "prevId": "7fe865fd-ad69-4633-8197-fce5dda31a09",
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

File located at `apps/backend/supabase/migrations/meta/0013_snapshot.json` in the Onlook repository.

---
**Generated**: 2025-11-15
