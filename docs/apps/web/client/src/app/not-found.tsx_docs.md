# Documentation: not-found.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/not-found.tsx`
- **Type**: TypeScript
- **Size**: 1351 bytes
- **Lines**: 30

## Source Preview

```tsx
'use client';

import { Icons } from '@onlook/ui/icons';
import Link from 'next/link';

export default function NotFound() {
    return (
        <main className="flex flex-1 flex-col items-center justify-center h-screen w-screen p-4 text-center">
            <div className="max-w-md space-y-6">
                <div className="space-y-2">
                    <h1 className="text-4xl font-bold tracking-tight text-foreground-primary">404</h1>
                    <h2 className="text-2xl font-semibold tracking-tight text-foreground-primary">Page not found</h2>
                    <p className="text-foreground-secondary">
                        {`The page you're looking for doesn't exist or has been moved.`}
                    </p>
                </div>

                <div className="flex justify-center">
                    <Link
                        href="/"
                        className="inline-flex items-center gap-2 rounded-md bg-primary px-4 py-2 text-sm font-medium text-primary-foreground shadow-sm hover:bg-primary/90 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary"
                    >
                        <Icons.ArrowLeft className="h-4 w-4" />
                        Back to home
                    </Link>
                </div>
            </div>
        </main>
    );
}
```

## Overview

File located at `apps/web/client/src/app/not-found.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
