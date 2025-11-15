# Documentation: preview.ts

## File Metadata
- **Path**: `packages/db/src/schema/domain/preview.ts`
- **Type**: TypeScript
- **Size**: 1021 bytes
- **Lines**: 22

## Source Preview

```ts
import { relations } from 'drizzle-orm';
import { pgTable, text, timestamp, uuid } from 'drizzle-orm/pg-core';
import { projects } from '../project';

export const PREVIEW_DOMAIN_PROJECT_RELATION_NAME = 'preview_domain_project';

export const previewDomains = pgTable('preview_domains', {
    id: uuid('id').primaryKey().defaultRandom(),
    fullDomain: text('full_domain').notNull().unique(),
    projectId: uuid('project_id').references(() => projects.id, { onDelete: 'cascade', onUpdate: 'cascade' }),
    createdAt: timestamp('created_at', { withTimezone: true }).defaultNow().notNull(),
    updatedAt: timestamp('updated_at', { withTimezone: true }).defaultNow().notNull(),
}).enableRLS();

export const previewDomainRelations = relations(previewDomains, ({ one }) => ({
    project: one(projects, {
        fields: [previewDomains.projectId],
        references: [projects.id],
        relationName: PREVIEW_DOMAIN_PROJECT_RELATION_NAME,
    }),
}));

export type PreviewDomain = typeof previewDomains.$inferSelect;
```

## Overview

File located at `packages/db/src/schema/domain/preview.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
