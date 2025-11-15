# Documentation: cancel-button.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/import/cancel-button.tsx`
- **Type**: TypeScript
- **Size**: 478 bytes
- **Lines**: 13

## Source Preview

```tsx
import { Routes } from '@/utils/constants';
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';
import Link from 'next/link';

export const CancelButton = () => {
    return (
        <Button variant="outline" asChild className="rounded-lg cursor-pointer px-3 py-2 !border-gray-200 border-[0.5px]">
            <Link href={Routes.HOME}>
                <Icons.CrossL className="w-4 h-4" /> Cancel
            </Link>
        </Button>
    );
};
```

## Overview

File located at `apps/web/client/src/app/projects/import/cancel-button.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
