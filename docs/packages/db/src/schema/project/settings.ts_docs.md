# Documentation: settings.ts

## File Metadata
- **Path**: `packages/db/src/schema/project/settings.ts`
- **Type**: TypeScript
- **Size**: 1144 bytes
- **Lines**: 26

## Source Preview

```ts
import { relations } from 'drizzle-orm';
import { jsonb, pgTable, text, uuid } from 'drizzle-orm/pg-core';
import { createInsertSchema, createUpdateSchema } from 'drizzle-zod';
import { projects } from './project';

export const projectSettings = pgTable('project_settings', {
    projectId: uuid('project_id')
        .notNull()
        .references(() => projects.id, { onDelete: 'cascade', onUpdate: 'cascade' })
        .unique(),
    runCommand: text('run_command').notNull().default(''),
    buildCommand: text('build_command').notNull().default(''),
    installCommand: text('install_command').notNull().default(''),
}).enableRLS();

export const projectSettingsInsertSchema = createInsertSchema(projectSettings);
export const projectSettingsUpdateSchema = createUpdateSchema(projectSettings);

export const projectSettingsRelations = relations(projectSettings, ({ one }) => ({
    project: one(projects, {
        fields: [projectSettings.projectId],
        references: [projects.id],
    }),
}));

export type ProjectSettings = typeof projectSettings.$inferSelect;
export type NewProjectSettings = typeof projectSettings.$inferInsert; 
```

## Overview

File located at `packages/db/src/schema/project/settings.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
