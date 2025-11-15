# Documentation: backfill-subscriptions.ts

## File Metadata
- **Path**: `packages/db/src/seed/stripe/backfill-subscriptions.ts`
- **Type**: TypeScript
- **Size**: 5330 bytes
- **Lines**: 137

## Source Preview

```ts
import { type Price } from '@/schema/subscription/price';
import type { Product } from '@/schema/subscription/product';
import { rateLimits } from '@/schema/subscription/rate-limits';
import { subscriptions, type Subscription } from '@/schema/subscription/subscription';
import { usageRecords } from '@/schema/subscription/usage';
import { users } from '@/schema/user/user';
import { db } from '@onlook/db/src/client';
import { UsageType } from '@onlook/models';
import { SubscriptionStatus } from '@onlook/stripe';
import { createStripeClient } from '@onlook/stripe/src/client';
import { and, asc, count, eq, gte, lt } from 'drizzle-orm';
import type { PgTransaction } from 'drizzle-orm/pg-core';
import { v4 as uuid } from 'uuid';

interface StripeItem {
    subscription: DbSubscription,
    stripeSubscriptionItemId: string,
    stripeCustomerId: string,
    stripeCurrentPeriodStart: Date,
    stripeCurrentPeriodEnd: Date,
}

interface DbSubscription extends Subscription {
    product: Product,
    price: Price,
}

export const getAllSubscriptions = async (): Promise<DbSubscription[]> => {
    const subs = (await db.query.subscriptions.findMany({
        // where: eq(subscriptions.status, SubscriptionStatus.ACTIVE),
        with: {
            product: true,
            price: true,
        },
        orderBy: asc(subscriptions.startedAt),
    }));

    return subs;
}

export const getStripeItems = async (subscriptions: DbSubscription[]) => {
    const stripe = createStripeClient();
    const items: StripeItem[] = [];

    for (const sub of subscriptions) {
        const subscriptionItem = await stripe.subscriptionItems.retrieve(sub.stripeSubscriptionItemId);
        const stripeCurrentPeriodStart = new Date(subscriptionItem.current_period_start * 1000);
        const stripeCurrentPeriodEnd = new Date(subscriptionItem.current_period_end * 1000);
        const stripeSubscription = await stripe.subscriptions.retrieve(sub.stripeSubscriptionId);

        items.push({
            subscription: sub,
            stripeSubscriptionItemId: sub.stripeSubscriptionItemId,
            stripeCustomerId: stripeSubscription.customer as string,
            stripeCurrentPeriodStart,
            stripeCurrentPeriodEnd,
        });
    }

    return items;
}

const insertRateLimit = async (tx: PgTransaction<any, any, any>, item: StripeItem) => {
    if (item.subscription.status !== SubscriptionStatus.ACTIVE) {
        return;
    }

    console.log(`Inserting rate limit for subscription ${item.subscription.id}`);

    // Count usage records within the current period
    const usageCountResult = await tx
        .select({ count: count() })
        .from(usageRecords)
        .where(
            and(
                eq(usageRecords.userId, item.subscription.userId),
                eq(usageRecords.type, UsageType.MESSAGE),
                gte(usageRecords.timestamp, item.stripeCurrentPeriodStart),
                lt(usageRecords.timestamp, item.stripeCurrentPeriodEnd)
            )
        );

    const usageCount = usageCountResult[0]?.count || 0;
    const remainingUsage = Math.max(0, item.subscription.price.monthlyMessageLimit - usageCount);

    const insertValue = {
        userId: item.subscription.userId,
        subscriptionId: item.subscription.id,
        startedAt: item.stripeCurrentPeriodStart,
        endedAt: item.stripeCurrentPeriodEnd,
        max: item.subscription.price.monthlyMessageLimit,
        left: remainingUsage,
        carryOverKey: uuid(),
        carryOverTotal: 0,
        stripeSubscriptionItemId: item.stripeSubscriptionItemId,
    }

    console.log(`Inserting rate limit for subscription ${item.subscription.id}: ${JSON.stringify(insertValue, null, 2)}`);

    // Insert rate limit record
```

## Overview

File located at `packages/db/src/seed/stripe/backfill-subscriptions.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
