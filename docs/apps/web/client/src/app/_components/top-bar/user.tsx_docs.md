# Documentation: user.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/top-bar/user.tsx`
- **Type**: TypeScript
- **Size**: 963 bytes
- **Lines**: 26

## Source Preview

```tsx
'use client';

import { CurrentUserAvatar } from '@/components/ui/avatar-dropdown';
import { api } from '@/trpc/react';
import { Routes } from '@/utils/constants';
import { Button } from '@onlook/ui/button';
import Link from 'next/link';

export const AuthButton = () => {
    const { data: user } = api.user.get.useQuery();
    return (
        <div className="flex items-center gap-3 mt-0">
            {user ? (
                <>
                    <Button variant="secondary" asChild className="rounded cursor-pointer">
                        <Link href={Routes.PROJECTS}>Projects</Link>
                    </Button>
                    <CurrentUserAvatar className="cursor-pointer hover:opacity-80" />
                </>
            ) : (
                <Button variant="secondary" asChild className="rounded cursor-pointer">
                    <Link href={Routes.LOGIN}>Sign In</Link>
                </Button>
            )}
        </div>
    );
};
```

## Overview

File located at `apps/web/client/src/app/_components/top-bar/user.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
