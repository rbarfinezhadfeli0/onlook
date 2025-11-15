# Documentation: page.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/callback/stripe/cancel/page.tsx`
- **Type**: TypeScript
- **Size**: 397 bytes
- **Lines**: 11

## Source Preview

```tsx
import { Icons } from "@onlook/ui/icons";
import MessageScreen from "../message-screen";

export default function Cancel() {
    return (
        <MessageScreen
            title="Subscription Canceled"
            message="Your subscription to Onlook has been canceled. You can now close this page."
            icon={<Icons.CheckCircled className="size-10 text-green-500" />}
        />
    );
}
```

## Overview

File located at `apps/web/client/src/app/callback/stripe/cancel/page.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
