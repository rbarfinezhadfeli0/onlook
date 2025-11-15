# Documentation: layout.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/layout.tsx`
- **Type**: TypeScript
- **Size**: 905 bytes
- **Lines**: 27

## Source Preview

```tsx
import { env } from "@/env";
import { Routes } from "@/utils/constants";
import { createClient } from "@/utils/supabase/server";
import { checkUserSubscriptionAccess } from "@/utils/subscription";
import { redirect } from "next/navigation";

export default async function Layout({ children }: Readonly<{ children: React.ReactNode }>) {
    const supabase = await createClient();
    const {
        data: { session },
    } = await supabase.auth.getSession();
    if (!session) {
        redirect(Routes.LOGIN);
    }

    // Check if user has an active subscription
    const { hasActiveSubscription, hasLegacySubscription } = await checkUserSubscriptionAccess(
        session.user.id,
        session.user.email,
    );

    // If no subscription, redirect to demo page
    if (!hasActiveSubscription && !hasLegacySubscription) {
        redirect(Routes.DEMO_ONLY);
    }

    return <>{children}</>;
}
```

## Overview

File located at `apps/web/client/src/app/project/layout.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
