# Documentation: layout.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/invitation/[id]/layout.tsx`
- **Type**: TypeScript
- **Size**: 669 bytes
- **Lines**: 24

## Source Preview

```tsx
import { createClient } from '@/utils/supabase/server';
import { type Metadata } from 'next';
import { HandleAuth } from './_components/auth';

export const metadata: Metadata = {
    title: 'Onlook',
    description: 'Onlook – Invitation',
};

export default async function Layout({ children }: Readonly<{ children: React.ReactNode }>) {
    const supabase = await createClient();
    const {
        data: { session },
    } = await supabase.auth.getSession();

    if (!session) {
        return <HandleAuth />;
    }
    return (
        <div className="w-screen h-screen flex flex-col items-center justify-center">
            {children}
        </div>
    );
}
```

## Overview

File located at `apps/web/client/src/app/invitation/[id]/layout.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
