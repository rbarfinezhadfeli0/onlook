# Documentation: delete.ts

## File Metadata
- **Path**: `apps/web/client/src/app/webhook/stripe/subscription/delete.ts`
- **Type**: TypeScript
- **Size**: 1626 bytes
- **Lines**: 45

## Source Preview

```ts
import { trackEvent } from '@/utils/analytics/server';
import { subscriptions } from '@onlook/db';
import { db } from '@onlook/db/src/client';
import { SubscriptionStatus } from '@onlook/stripe';
import { eq } from 'drizzle-orm';
import Stripe from 'stripe';
import { extractIdsFromEvent } from './helpers';

export const handleSubscriptionDeleted = async (
    receivedEvent: Stripe.CustomerSubscriptionDeletedEvent,
) => {
    const { stripeSubscriptionId } = extractIdsFromEvent(receivedEvent);

    const res = await db
        .update(subscriptions)
        .set({
            status: SubscriptionStatus.CANCELED,
            endedAt: new Date(),
        })
        .where(eq(subscriptions.stripeSubscriptionId, stripeSubscriptionId));

    console.log('Subscription cancelled: ', res);
    await trackSubscriptionCancelled(stripeSubscriptionId);
    return new Response(JSON.stringify({ ok: true }), { status: 200 });
};

const trackSubscriptionCancelled = async (stripeSubscriptionId: string) => {
    try {
        const subscription = await db.query.subscriptions.findFirst({
            where: eq(subscriptions.stripeSubscriptionId, stripeSubscriptionId),
        });
        if (subscription) {
            trackEvent({
                distinctId: subscription.userId,
                event: 'user_subscription_cancelled',
                properties: {
                    $set: {
                        subscription_cancelled_at: new Date(),
                    }
                }
            })
        }
    } catch (error) {
        console.error('Error tracking user subscription cancelled: ', error)
    }
}
```

## Overview

File located at `apps/web/client/src/app/webhook/stripe/subscription/delete.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
