# Documentation: functions.ts

## File Metadata
- **Path**: `packages/stripe/src/functions.ts`
- **Type**: TypeScript
- **Size**: 4950 bytes
- **Lines**: 184

## Source Preview

```ts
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
```

## Overview

File located at `packages/stripe/src/functions.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
