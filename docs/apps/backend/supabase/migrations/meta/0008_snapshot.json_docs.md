# Documentation: 0008_snapshot.json

## File Metadata
- **Path**: `apps/backend/supabase/migrations/meta/0008_snapshot.json`
- **Type**: JSON
- **Size**: 19579 bytes
- **Lines**: 780

## Source Preview

```json
{
  "id": "190b8f91-9fa5-44da-a7db-e38b9154da04",
  "prevId": "138016e8-55b3-439e-9bc9-f5f2d1b38bb6",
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
          "columnsFrom": [
            "project_id"
          ],
          "tableTo": "projects",
          "columnsTo": [
            "id"
          ],
          "onUpdate": "cascade",
          "onDelete": "cascade"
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

File located at `apps/backend/supabase/migrations/meta/0008_snapshot.json` in the Onlook repository.

---
**Generated**: 2025-11-15
