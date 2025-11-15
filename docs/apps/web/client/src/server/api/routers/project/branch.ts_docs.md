# Documentation: branch.ts

## File Metadata
- **Path**: `apps/web/client/src/server/api/routers/project/branch.ts`
- **Type**: TypeScript
- **Size**: 15442 bytes
- **Lines**: 356

## Source Preview

```ts
import { CodeProvider, getStaticCodeProvider } from '@onlook/code-provider';
import { getSandboxPreviewUrl, SandboxTemplates, Templates } from '@onlook/constants';
import { branches, branchInsertSchema, branchUpdateSchema, canvases, createDefaultFrame, frames, fromDbBranch, fromDbFrame } from '@onlook/db';
import type { Frame } from '@onlook/models';
import { calculateNonOverlappingPosition, generateUniqueBranchName } from '@onlook/utility';
import { TRPCError } from '@trpc/server';
import { and, eq } from 'drizzle-orm';
import { v4 as uuidv4 } from 'uuid';
import { z } from 'zod';
import { createTRPCRouter, protectedProcedure } from '../../trpc';
import { extractCsbPort } from './helper';

// Helper function to get existing frames in a canvas
async function getExistingFrames(tx: any, canvasId: string): Promise<Frame[]> {
    const dbFrames = await tx.query.frames.findMany({
        where: eq(frames.canvasId, canvasId),
    });
    return dbFrames.map(fromDbFrame);
}

export const branchRouter = createTRPCRouter({
    getByProjectId: protectedProcedure
        .input(
            z.object({
                projectId: z.string(),
                onlyDefault: z.boolean().optional(),
            }),
        )
        .query(async ({ ctx, input }) => {
            const dbBranches = await ctx.db.query.branches.findMany({
                where: input.onlyDefault ?
                    and(eq(branches.isDefault, true), eq(branches.projectId, input.projectId)) :
                    eq(branches.projectId, input.projectId),
            });
            // TODO: Create a default branch if none exists for backwards compatibility

            if (!dbBranches || dbBranches.length === 0) {
                throw new TRPCError({
                    code: 'NOT_FOUND',
                    message: 'Branches not found',
                });
            }
            return dbBranches.map(fromDbBranch);
        }),
    create: protectedProcedure
        .input(branchInsertSchema)
        .mutation(async ({ ctx, input }) => {
            try {
                await ctx.db.insert(branches).values(input);
                return true;
            } catch (error) {
                console.error('Error creating branch', error);
                return false;
            }
        }),
    update: protectedProcedure.input(branchUpdateSchema).mutation(async ({ ctx, input }) => {
        try {
            await ctx.db
                .update(branches)
                .set({ ...input, updatedAt: new Date() })
                .where(
                    eq(branches.id, input.id)
                );
            return true;
        } catch (error) {
            console.error('Error updating branch', error);
            return false;
        }
    }),
    delete: protectedProcedure
        .input(
            z.object({
                branchId: z.string().uuid(),
            }),
        )
        .mutation(async ({ ctx, input }) => {
            try {
                await ctx.db.delete(branches).where(eq(branches.id, input.branchId));
                return true;
            } catch (error) {
                console.error('Error deleting branch', error);
                return false;
            }
        }),
    fork: protectedProcedure
        .input(
            z.object({
                branchId: z.uuid(),
            }),
        )
        .mutation(async ({ ctx, input }) => {
            try {
                // Get source branch with its frames to extract port
                const sourceBranch = await ctx.db.query.branches.findFirst({
                    where: eq(branches.id, input.branchId),
                    with: {
                        frames: true,
                    },
                });
```

## Overview

File located at `apps/web/client/src/server/api/routers/project/branch.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
