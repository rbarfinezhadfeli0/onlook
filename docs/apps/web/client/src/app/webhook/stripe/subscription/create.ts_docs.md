# create.ts

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/webhook/stripe/subscription/create.ts`
- **Extension**: .ts
- **Size**: 3,842 characters, 305 words, 109 lines
- **Language**: typescript

## Original Source

```typescript
import { trackEvent } from '@/utils/analytics/server';
import { prices, rateLimits, subscriptions, users } from '@onlook/db';
import { db } from '@onlook/db/src/client';
import { SubscriptionStatus } from '@onlook/stripe';
import { eq } from 'drizzle-orm';
import Stripe from 'stripe';
import { v4 as uuid } from 'uuid';
import { extractIdsFromEvent } from './helpers';

export const handleSubscriptionCreated = async (
    receivedEvent: Stripe.CustomerSubscriptionCreatedEvent,
) => {
    const {
        stripeSubscriptionId,
        stripeSubscriptionItemId,
        stripePriceId,
        stripeCustomerId,
        currentPeriodStart,
        currentPeriodEnd,
    } = extractIdsFromEvent(receivedEvent);

    const price = await db.query.prices.findFirst({
        where: eq(prices.stripePriceId, stripePriceId),
    });

    if (!price) {
        throw new Error(`No price found for price ID: ${stripePriceId}`);
    }

    const user = await db.query.users.findFirst({
        where: eq(users.stripeCustomerId, stripeCustomerId),
    });

    if (!user) {
        throw new Error(`No user found for customer ID: ${stripeCustomerId}`);
    }

    // Update or create subscription
    const [sub, rateLimit] = await db.transaction(async (tx) => {
        // If it does not exist then we create it and we create the rate limit.
        // The cases have to be separated because the code would otherwise add additional rate limits.
        const [data] = await tx
            .insert(subscriptions)
            .values({
                userId: user.id,
                priceId: price.id,
                productId: price.productId,
                status: SubscriptionStatus.ACTIVE,
                stripeCustomerId,
                stripeSubscriptionId: stripeSubscriptionId,
                stripeSubscriptionItemId: stripeSubscriptionItemId,
                stripeCurrentPeriodStart: currentPeriodStart,
                stripeCurrentPeriodEnd: currentPeriodEnd,
            })
            .onConflictDoUpdate({
                target: [subscriptions.stripeSubscriptionItemId],
                set: {
                    // Left in case there are concurrent webhook requests for the same subscription
                    userId: user.id,
                    priceId: price.id,
                    productId: price.productId,
                    status: SubscriptionStatus.ACTIVE,
                    stripeCustomerId,
                    stripeSubscriptionId: stripeSubscriptionId,
                    stripeCurrentPeriodStart: currentPeriodStart,
                    stripeCurrentPeriodEnd: currentPeriodEnd,
                },
            })
            .returning();

        if (!data) {
            console.error('[[handleSubscriptionCreated]] No subscription was upserted.');
            throw new Error('No subscription was upserted.');
        }

        const [rateLimit] = await tx
            .insert(rateLimits)
            .values({
                userId: user.id,
                subscriptionId: data.id,
                max: price.monthlyMessageLimit,
                left: price.monthlyMessageLimit,
                startedAt: currentPeriodStart,
                endedAt: currentPeriodEnd,
                carryOverKey: uuid(),
                carryOverTotal: 0,
                stripeSubscriptionItemId,
            })
            .returning();

        return [data, rateLimit];
    });

    trackEvent({
        distinctId: user.id,
        event: 'user_subscription_created',
        properties: {
            priceId: price.id,
            productId: price.productId,
            $set: {
                subscription_created_at: new Date(),
            }
        }
    })

    console.log('Checkout session completed: ', sub, rateLimit);
    return new Response(JSON.stringify({ ok: true }), { status: 200 });
};

```

## High-Level Overview

This file is located at `apps/web/client/src/app/webhook/stripe/subscription/create.ts` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `handleSubscriptionCreated`

### Dependencies/Imports

- `@/utils/analytics/server`
- `@onlook/db`
- `@onlook/db/src/client`
- `@onlook/stripe`
- `drizzle-orm`
- `stripe`
- `uuid`
- `./helpers`

## Usage Examples

See the source code above for implementation details.

## Performance & Security Notes

- Review this file for any security-sensitive operations
- Check for proper input validation and error handling
- Ensure no hardcoded credentials or secrets

## Related Files

This file may interact with other files in the repository. See folder documentation for context.

## Tests

Check for corresponding test files in test directories.

---
*Documentation generated by Repo Book Generator v1.0.0*
