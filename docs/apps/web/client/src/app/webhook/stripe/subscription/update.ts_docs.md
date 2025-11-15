# Documentation: update.ts

## File Metadata
- **Path**: `apps/web/client/src/app/webhook/stripe/subscription/update.ts`
- **Type**: TypeScript
- **Size**: 11011 bytes
- **Lines**: 303

## Source Preview

```ts
import { trackEvent } from '@/utils/analytics/server';
import { prices, rateLimits, subscriptions } from '@onlook/db';
import { db } from '@onlook/db/src/client';
import {
    getSubscriptionSchedule,
    isTierUpgrade,
    ScheduledSubscriptionAction,
    SubscriptionStatus,
} from '@onlook/stripe';
import { and, eq } from 'drizzle-orm';
import Stripe from 'stripe';
import { v4 as uuid } from 'uuid';
import { extractIdsFromEvent } from './helpers';

export const handleSubscriptionUpdated = async (
    receivedEvent: Stripe.CustomerSubscriptionUpdatedEvent,
) => {
    const {
        stripeSubscriptionItemId,
        stripeSubscriptionId,
        stripeSubscriptionScheduleId,
        stripePriceId,
        currentPeriodStart,
        currentPeriodEnd,
    } = extractIdsFromEvent(receivedEvent);
    const stripeSubscription = receivedEvent.data.object;

    const subscription = await db.query.subscriptions.findFirst({
        where: eq(subscriptions.stripeSubscriptionId, stripeSubscriptionId),
    });

    if (!subscription) {
        throw new Error('Subscription not found');
    }

    const newPrice = await db.query.prices.findFirst({
        where: eq(prices.stripePriceId, stripePriceId),
    });

    if (!newPrice) {
        throw new Error(`No price found for updated price ID: ${stripePriceId}`);
    }

    const currentPriceId = subscription.priceId;
    const currentPrice = await db.query.prices.findFirst({
        where: eq(prices.id, currentPriceId),
    });

    if (!currentPrice) {
        throw new Error(`No price found for current price ID: ${currentPriceId}`);
    }

    const isUpgrade = isTierUpgrade(currentPrice, newPrice);
    const isRenewal =
        stripeSubscription.status === SubscriptionStatus.ACTIVE &&
        +currentPeriodEnd !== +subscription.stripeCurrentPeriodEnd;

    let renew = false;
    // Update subscription if price changed
    if (isUpgrade) {
        renew = await handleSubscriptionUpgrade(
            subscription,
            currentPrice,
            currentPeriodStart,
            currentPeriodEnd,
            stripeSubscriptionItemId,
            newPrice,
            isUpgrade,
        );
    } else if (isRenewal) {
        // Based on the doc/dashboard, it is not possible to programmatically update the current period start and end.
        // If it is updated then the subscription is renewed.
        // Creating a new invoice may trigger this block to run; unless the invoice includes an upgrade.
        renew = true;
    }

    if (renew) {
        await handleSubscriptionRenewed(
            subscription,
            currentPeriodStart,
            currentPeriodEnd,
            stripeSubscriptionItemId,
            newPrice,
        );
    }

    // If the subscription is cancelled, schedule the cancellation in database for display purposes.
    if (stripeSubscription.cancel_at) {
        const cancelAt = new Date(stripeSubscription.cancel_at * 1000);
        await db.transaction(async (tx) => {
            await tx
                .update(subscriptions)
                .set({
                    priceId: newPrice.id,
                    scheduledAction: ScheduledSubscriptionAction.CANCELLATION,
                    scheduledChangeAt: cancelAt,
                    stripeSubscriptionItemId,
                })
                .where(eq(subscriptions.id, subscription.id));
        });
```

## Overview

File located at `apps/web/client/src/app/webhook/stripe/subscription/update.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
