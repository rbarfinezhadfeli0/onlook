# Documentation: migrate-to-branching.ts

## File Metadata
- **Path**: `packages/db/src/migration-scripts/migrate-to-branching.ts`
- **Type**: TypeScript
- **Size**: 15504 bytes
- **Lines**: 446

## Source Preview

```ts
import { config } from 'dotenv';
import { and, eq, inArray, isNull } from 'drizzle-orm';
import { v4 as uuidv4 } from 'uuid';
import { db } from '../client';
import { createDefaultBranch } from '../defaults/branch';
import type { Branch, Project } from '../schema';
import { branches as branchesTable, canvases, frames, projects } from '../schema';

// Load .env file
config({ path: '../../.env' });

/**
 * Migration script to transition existing projects to the new branching structure
 * 
 * This script:
 * 1. Creates a default branch for each existing project that doesn't have one
 * 2. Migrates sandboxId from projects to the default branch (generates if null)
 * 3. Updates all existing frames to reference the default branch
 * 4. Handles edge cases and validates completeness
 */

interface LegacyProject extends Project {
    sandboxId: string | null;
    sandboxUrl: string | null;
}

// Helper function to chunk array into smaller batches
function chunkArray<T>(array: T[], chunkSize: number): T[][] {
    const chunks: T[][] = [];
    for (let i = 0; i < array.length; i += chunkSize) {
        chunks.push(array.slice(i, i + chunkSize));
    }
    return chunks;
}

// Utility function to handle database insert with retry logic
async function insertWithConstraintRetry<T>(
    operation: () => Promise<void>,
    entityType: string,
    batchNumber?: number
): Promise<void> {
    try {
        await operation();
    } catch (error: any) {
        if (error?.code === '23505' || error?.message?.includes('duplicate') || error?.message?.includes('unique')) {
            const batchInfo = batchNumber ? ` batch ${batchNumber}` : '';
            console.log(`    └─ ${entityType}${batchInfo} already exist (safe to continue)`);
        } else {
            throw error;
        }
    }
}

// Check current migration status
async function checkMigrationStatus(): Promise<{
    totalProjects: number;
    totalBranches: number;
    framesWithoutBranches: number;
    isCompleted: boolean;
    isPartial: boolean;
}> {
    const totalProjects = await db.select({ count: projects.id }).from(projects);
    const totalBranches = await db.select({ count: branchesTable.id }).from(branchesTable);
    const framesWithoutBranches = await db
        .select({ count: frames.id })
        .from(frames)
        .where(isNull(frames.branchId));

    const isCompleted = totalBranches.length > 0 &&
        totalBranches.length === totalProjects.length &&
        framesWithoutBranches.length === 0;
    const isPartial = totalBranches.length > 0 && !isCompleted;

    return {
        totalProjects: totalProjects.length,
        totalBranches: totalBranches.length,
        framesWithoutBranches: framesWithoutBranches.length,
        isCompleted,
        isPartial
    };
}

// Get projects that need migration
async function getProjectsToMigrate() {
    return await db
        .select()
        .from(projects)
        .leftJoin(branchesTable, eq(projects.id, branchesTable.projectId))
        .where(isNull(branchesTable.id));
}

// Create branch objects for projects
function createBranchesForProjects(projectsToMigrate: Awaited<ReturnType<typeof getProjectsToMigrate>>): Branch[] {
    const newBranches: Branch[] = [];

    for (const { projects: project } of projectsToMigrate) {
        console.log(`🔀 Creating default branch for project: ${project.name} (${project.id})`);

        const legacyProject = project as LegacyProject;
        const sandboxId = legacyProject.sandboxId || uuidv4();
```

## Overview

File located at `packages/db/src/migration-scripts/migrate-to-branching.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
