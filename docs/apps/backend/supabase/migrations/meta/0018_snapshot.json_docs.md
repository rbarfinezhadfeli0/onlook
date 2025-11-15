# Documentation: 0018_snapshot.json

## File Metadata
- **Path**: `apps/backend/supabase/migrations/meta/0018_snapshot.json`
- **Type**: JSON
- **Size**: 62675 bytes
- **Lines**: 2404

## Source Preview

```json
{
  "id": "c726b804-42fb-40b6-a5d3-6b66e5a50620",
  "prevId": "c208e744-6364-4488-bf96-d462f35ea5d1",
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
        "branch_id": {
          "name": "branch_id",
          "type": "uuid",
          "primaryKey": false,
          "notNull": false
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
        },
        "type": {
```

## Overview

File located at `apps/backend/supabase/migrations/meta/0018_snapshot.json` in the Onlook repository.

---
**Generated**: 2025-11-15
