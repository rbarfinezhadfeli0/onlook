# Documentation: page.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/callback/stripe/success/page.tsx`
- **Type**: TypeScript
- **Size**: 415 bytes
- **Lines**: 13

## Source Preview

```tsx
'use client';

import { Icons } from "@onlook/ui/icons";
import MessageScreen from "../message-screen";

export default function Success() {
    return (
        <MessageScreen
            title="Subscription Activated!"
            message="Your subscription to Onlook has been activated. You can now close this page."
            icon={<Icons.CheckCircled className="size-10 text-green-500" />}
        />
    )
}
```

## Overview

File located at `apps/web/client/src/app/callback/stripe/success/page.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
