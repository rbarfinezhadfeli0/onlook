# Documentation: subscription.ts

## File Metadata
- **Path**: `apps/web/client/src/server/api/routers/subscription/subscription.ts`
- **Type**: TypeScript
- **Size**: 8691 bytes
- **Lines**: 216

## Source Preview

```ts
import { Routes } from '@/utils/constants';
import { legacySubscriptions, prices, subscriptions, fromDbSubscription, users } from '@onlook/db';
import { createBillingPortalSession, createCheckoutSession, createCustomer, isTierUpgrade, PriceKey, releaseSubscriptionSchedule, SubscriptionStatus, updateSubscription, updateSubscriptionNextPeriod } from '@onlook/stripe';
import { and, eq, isNull } from 'drizzle-orm';
import { headers } from 'next/headers';
import { z } from 'zod';
import { createTRPCRouter, protectedProcedure } from '../../trpc';

export const subscriptionRouter = createTRPCRouter({
    getLegacySubscriptions: protectedProcedure.query(async ({ ctx }) => {
        const user = ctx.user;
        const subscription = await ctx.db.query.legacySubscriptions.findFirst({
            where: and(
                eq(legacySubscriptions.email, user.email),
                isNull(legacySubscriptions.redeemAt),
            ),
        });
        return subscription ?? null;
    }),
    get: protectedProcedure.query(async ({ ctx }) => {
        const user = ctx.user;
        const subscription = await ctx.db.query.subscriptions.findFirst({
            where: and(
                eq(subscriptions.userId, user.id),
                eq(subscriptions.status, SubscriptionStatus.ACTIVE),
            ),
            with: {
                product: true,
                price: true,
            },
        });

        if (!subscription) {
            console.log('No active subscription found for user', user.id);
            return null;
        }

        // If there is a scheduled price, we need to fetch it from the database.
        let scheduledPrice = null;
        if (subscription.scheduledPriceId) {
            scheduledPrice = await ctx.db.query.prices.findFirst({
                where: eq(prices.id, subscription.scheduledPriceId),
            }) ?? null;
        }

        return fromDbSubscription(subscription, scheduledPrice);
    }),
    getPriceId: protectedProcedure.input(z.object({
        priceKey: z.nativeEnum(PriceKey),
    })).mutation(async ({ input, ctx }) => {
        const price = await ctx.db.query.prices.findFirst({
            where: eq(prices.key, input.priceKey),
        });

        if (!price) {
            throw new Error(`Price not found for key: ${input.priceKey}`);
        }

        return price.stripePriceId;
    }),
    checkout: protectedProcedure.input(z.object({
        priceId: z.string(),
    })).mutation(async ({ ctx, input }) => {
        const originUrl = (await headers()).get('origin');
        const user = ctx.user;
        const userData = await ctx.db.query.users.findFirst({
            where: eq(users.id, user.id),
        });

        if (!userData) {
            throw new Error('User not found');
        }

        let stripeCustomerId = userData?.stripeCustomerId;
        if (!stripeCustomerId) {
            // Store Stripe's customer ID as it is available in all customer-related events and
            // API requests.
            // Important, it may seem like a good idea to check if the customer already exists
            // by looking up the email in Stripe, however, this can be a security risk since
            // a user may sign up with an email that is not their own.
            // This may happen when a user changes their email address in the app and the email
            // is not updated in Stripe.
            const customer = await createCustomer({
                name: (userData.firstName
                    ? userData.firstName + ' ' + userData.lastName
                    : userData.displayName) || "",
                email: user.email ?? userData.email,
            });

            await ctx.db.update(users).set({ stripeCustomerId: customer.id }).where(eq(users.id, user.id));
            stripeCustomerId = customer.id;
        }

        const session = await createCheckoutSession({
            priceId: input.priceId,
            userId: user.id,
            stripeCustomerId,
            successUrl: `${originUrl}${Routes.CALLBACK_STRIPE_SUCCESS}`,
            cancelUrl: `${originUrl}${Routes.CALLBACK_STRIPE_CANCEL}`,
        });
```

## Overview

File located at `apps/web/client/src/server/api/routers/subscription/subscription.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
