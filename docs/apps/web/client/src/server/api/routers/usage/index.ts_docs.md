# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/server/api/routers/usage/index.ts`
- **Type**: TypeScript
- **Size**: 7034 bytes
- **Lines**: 192

## Source Preview

```ts
import { rateLimits, subscriptions, usageRecords } from '@onlook/db';
import { UsageType, type UsageResult } from '@onlook/models';
import { FREE_PRODUCT_CONFIG, SubscriptionStatus } from '@onlook/stripe';
import { sub } from 'date-fns/sub';
import { and, desc, eq, gt, gte, lt, lte, ne, sql, sum } from 'drizzle-orm';
import type { PgTransaction } from 'drizzle-orm/pg-core';
import { z } from 'zod';
import { createTRPCRouter, protectedProcedure } from '../../trpc';

export const usageRouter = createTRPCRouter({
    get: protectedProcedure.query(async ({ ctx }): Promise<UsageResult> => {
        const user = ctx.user;
        return ctx.db.transaction(async (tx) => {
            // Calculate date ranges
            const now = new Date();
            // If the user has an active subscription then they can use their rate limits (including carry-over)
            const subscription = await tx.query.subscriptions.findFirst({
                where: and(eq(subscriptions.userId, user.id), eq(subscriptions.status, SubscriptionStatus.ACTIVE)),
            });

            // if no subscription then user is on a free plan
            if (!subscription) {
                return getFreePlanUsage(tx, user.id, now);
            }
            return getSubscriptionUsage(tx, user.id, now);
        });
    }),

    increment: protectedProcedure.input(z.object({
        type: z.enum(UsageType),
        traceId: z.string().optional(),
    })).mutation(async ({ ctx, input }) => {
        const user = ctx.user;
        // running a transaction helps with concurrency issues and ensures that
        // the usage is incremented atomically
        return ctx.db.transaction(async (tx) => {
            // users on free plans don't have their rate limits stored in the database
            // the limits are calculated on the fly instead
            const subscription = await tx.query.subscriptions.findFirst({
                where: and(eq(subscriptions.userId, user.id), eq(subscriptions.status, SubscriptionStatus.ACTIVE)),
            });

            let rateLimitId: string | undefined;
            if (subscription) {
                const now = new Date();
                const [limit] = await tx
                    .select({ id: rateLimits.id, left: rateLimits.left })
                    .from(rateLimits)
                    .where(and(
                        eq(rateLimits.userId, user.id),
                        lte(rateLimits.startedAt, now),
                        gte(rateLimits.endedAt, now),
                        ne(rateLimits.left, 0),
                    ))
                    // deduct from the credits that have carried over the most
                    // (in other words, the oldest credits)
                    .orderBy(desc(rateLimits.carryOverTotal))
                    .limit(1);

                // if there are no credits left then rollback
                if (!limit?.left) {
                    tx.rollback();
                    return;
                }

                await tx.update(rateLimits).set({
                    left: sql`${rateLimits.left} - 1`,
                }).where(and(
                    eq(rateLimits.id, limit.id),
                ));

                rateLimitId = limit.id;
            }

            const usageRecord = await tx.insert(usageRecords).values({
                userId: user.id,
                type: input.type,
                timestamp: new Date(),
                traceId: input.traceId,
            }).onConflictDoNothing().returning({ id: usageRecords.id });

            return { rateLimitId, usageRecordId: usageRecord?.[0]?.id };
        });
    }),

    revertIncrement: protectedProcedure.input(z.object({
        usageRecordId: z.string().optional(),
        rateLimitId: z.string().optional(),
    })).mutation(async ({ ctx, input }) => {
        return ctx.db.transaction(async (tx) => {
            if (input.rateLimitId) {
                await tx.update(rateLimits).set({
                    left: sql`${rateLimits.left} + 1`,
                }).where(and(
                    eq(rateLimits.id, input.rateLimitId),
                ));
            }

            if (input.usageRecordId) {
                await tx.delete(usageRecords).where(and(eq(usageRecords.id, input.usageRecordId)));
```

## Overview

File located at `apps/web/client/src/server/api/routers/usage/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
