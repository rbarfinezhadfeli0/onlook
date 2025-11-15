# Documentation: types.ts

## File Metadata
- **Path**: `packages/stripe/src/types.ts`
- **Type**: TypeScript
- **Size**: 1119 bytes
- **Lines**: 54

## Source Preview

```ts
import type { PriceKey } from "./constants";

export enum ProductType {
    FREE = 'free',
    PRO = 'pro',
}

export enum SubscriptionStatus {
    ACTIVE = 'active',
    CANCELED = 'canceled',
}

export enum ScheduledSubscriptionAction {
    PRICE_CHANGE = 'price_change',
    CANCELLATION = 'cancellation',
}

export interface Product {
    name: string;
    type: ProductType;
    stripeProductId: string;
}

export interface Price {
    id: string;
    productId: string;
    key: PriceKey;
    monthlyMessageLimit: number;
    stripePriceId: string;
}

export interface Subscription {
    id: string;
    status: SubscriptionStatus;
    startedAt: Date;
    endedAt: Date | null;
    product: Product;
    price: Price;
    scheduledChange: ScheduledChange | null;

    // Stripe
    stripeSubscriptionId: string;
    stripeSubscriptionItemId: string;
    stripeCustomerId: string;
}

export interface ScheduledChange {
    scheduledAction: ScheduledSubscriptionAction;
    scheduledChangeAt: Date;

    // Only present for price changes
    price: Price | null;
    stripeSubscriptionScheduleId: string | null;
}
```

## Overview

File located at `packages/stripe/src/types.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
