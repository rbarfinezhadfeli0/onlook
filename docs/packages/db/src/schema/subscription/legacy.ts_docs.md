# Documentation: legacy.ts

## File Metadata
- **Path**: `packages/db/src/schema/subscription/legacy.ts`
- **Type**: TypeScript
- **Size**: 516 bytes
- **Lines**: 10

## Source Preview

```ts
import { pgTable, text, timestamp } from 'drizzle-orm/pg-core';

export const legacySubscriptions = pgTable('legacy_subscriptions', {
    email: text('email').notNull().primaryKey(),
    stripeCouponId: text('stripe_coupon_id').notNull(),
    stripePromotionCodeId: text('stripe_promotion_code_id').notNull(),
    stripePromotionCode: text('stripe_promotion_code').notNull(),
    redeemAt: timestamp('redeem_at', { withTimezone: true }),
    redeemBy: timestamp('redeem_by', { withTimezone: true }),
}).enableRLS();
```

## Overview

File located at `packages/db/src/schema/subscription/legacy.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
