# Documentation: subscription.ts

## File Metadata
- **Path**: `apps/web/client/src/utils/subscription.ts`
- **Type**: TypeScript
- **Size**: 1086 bytes
- **Lines**: 36

## Source Preview

```ts
import { and, eq, isNull } from 'drizzle-orm';

import { legacySubscriptions, subscriptions } from '@onlook/db';
import { db } from '@onlook/db/src/client';
import { SubscriptionStatus } from '@onlook/stripe';

interface UserSubscriptionStatus {
    hasActiveSubscription: boolean;
    hasLegacySubscription: boolean;
}

export async function checkUserSubscriptionAccess(
    userId: string,
    userEmail?: string | null,
): Promise<UserSubscriptionStatus> {
    const subscription = await db.query.subscriptions.findFirst({
        where: and(
            eq(subscriptions.userId, userId),
            eq(subscriptions.status, SubscriptionStatus.ACTIVE),
        ),
    });

    const legacySubscription = userEmail
        ? await db.query.legacySubscriptions.findFirst({
              where: and(
                  eq(legacySubscriptions.email, userEmail),
                  isNull(legacySubscriptions.redeemAt),
              ),
          })
        : null;

    return {
        hasActiveSubscription: !!subscription,
        hasLegacySubscription: !!legacySubscription,
    };
}
```

## Overview

File located at `apps/web/client/src/utils/subscription.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
