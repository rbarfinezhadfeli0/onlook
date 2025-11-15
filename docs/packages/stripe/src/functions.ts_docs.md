# functions.ts

## File Metadata
- **Type**: Text file
- **Path**: `packages/stripe/src/functions.ts`
- **Extension**: .ts
- **Size**: 4,950 characters, 428 words, 185 lines
- **Language**: typescript

## Original Source

```typescript
import Stripe from 'stripe';
import { createStripeClient } from './client';
import type { Price } from './types';

export const createCustomer = async ({ name, email }: { name: string; email: string }) => {
    const stripe = createStripeClient();
    return stripe.customers.create({ name, email });
};

export const isTierUpgrade = (currentPrice: Price, newPrice: Price) => {
    return newPrice.monthlyMessageLimit > currentPrice.monthlyMessageLimit;
};

export const createCheckoutSession = async ({
    priceId,
    userId,
    stripeCustomerId,
    successUrl,
    cancelUrl,
    existing,
}: {
    priceId: string;
    userId: string;
    stripeCustomerId: string;
    existing?: {
        subscriptionId: string;
        customerId: string;
    };
    successUrl: string;
    cancelUrl: string;
}) => {
    const stripe = createStripeClient();
    let session: Stripe.Checkout.Session;
    if (existing) {
        session = await stripe.checkout.sessions.create({
            mode: 'subscription',
            customer: stripeCustomerId,
            line_items: [
                {
                    price: priceId,
                    quantity: 1,
                },
            ],
            payment_method_types: ['card'],
            metadata: {
                user_id: userId,
            },
            allow_promotion_codes: true,
            success_url: successUrl,
            cancel_url: cancelUrl,
            subscription_data: {
                proration_behavior: 'create_prorations',
            },
        });
    } else {
        session = await stripe.checkout.sessions.create({
            mode: 'subscription',
            customer: stripeCustomerId,
            line_items: [
                {
                    price: priceId,
                    quantity: 1,
                },
            ],
            payment_method_types: ['card'],
            metadata: {
                user_id: userId,
            },
            allow_promotion_codes: true,
            success_url: successUrl,
            cancel_url: cancelUrl,
        });
    }
    return session;
};

export const createBillingPortalSession = async ({
    customerId,
    returnUrl,
}: {
    customerId: string;
    returnUrl: string;
}) => {
    const stripe = createStripeClient();
    return await stripe.billingPortal.sessions.create({
        customer: customerId,
        return_url: returnUrl,
    });
};

export const updateSubscription = async ({
    subscriptionId,
    subscriptionItemId,
    priceId,
}: {
    subscriptionId: string;
    subscriptionItemId: string;
    priceId: string;
}) => {
    const stripe = createStripeClient();
    return stripe.subscriptions.update(subscriptionId, {
        items: [
            {
                id: subscriptionItemId,
                price: priceId,
            },
        ],
        proration_behavior: 'always_invoice',
    });
};

export const updateSubscriptionNextPeriod = async ({
    subscriptionId,
    priceId,
}: {
    subscriptionId: string;
    priceId: string;
}) => {
    const stripe = createStripeClient();

    // Step 1: Create a subscription schedule from the current subscription
    const schedule = await stripe.subscriptionSchedules.create({
        from_subscription: subscriptionId,
    });

    const currentPhase = schedule.phases[0];
    if (!currentPhase) {
        throw new Error('No current phase found');
    }
    const currentItem = currentPhase.items[0];
    if (!currentItem) {
        throw new Error('No current item found');
    }

    const currentPrice = currentItem.price.toString();
    if (!currentPrice) {
        throw new Error('No current price found');
    }

    // Step 2: Add a new phase that updates the price starting next billing period
    const updatedSchedule = await stripe.subscriptionSchedules.update(schedule.id, {
        phases: [
            {
                items: [
                    {
                        price: currentPrice,
                        quantity: currentItem.quantity,
                    },
                ],
                start_date: currentPhase.start_date,
                end_date: currentPhase.end_date,
            },
            {
                items: [
                    {
                        price: priceId,
                        quantity: 1,
                    },
                ],
                iterations: 1,
            },
        ],
    });

    return updatedSchedule;
};

export const releaseSubscriptionSchedule = async ({
    subscriptionScheduleId,
}: {
    subscriptionScheduleId: string;
}) => {
    const stripe = createStripeClient();
    return await stripe.subscriptionSchedules.release(subscriptionScheduleId);
};

export const getSubscriptionSchedule = async ({
    subscriptionScheduleId,
}: {
    subscriptionScheduleId: string;
}) => {
    const stripe = createStripeClient();
    return stripe.subscriptionSchedules.retrieve(subscriptionScheduleId);
};

```

## High-Level Overview

This file is located at `packages/stripe/src/functions.ts` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `createCustomer`
- `isTierUpgrade`
- `createCheckoutSession`
- `createBillingPortalSession`
- `updateSubscription`
- `updateSubscriptionNextPeriod`
- `releaseSubscriptionSchedule`
- `getSubscriptionSchedule`

### Dependencies/Imports

- `stripe`
- `./client`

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
