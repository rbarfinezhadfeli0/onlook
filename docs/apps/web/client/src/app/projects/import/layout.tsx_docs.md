# Documentation: layout.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/import/layout.tsx`
- **Type**: TypeScript
- **Size**: 596 bytes
- **Lines**: 20

## Source Preview

```tsx
import { Routes } from '@/utils/constants';
import { createClient } from '@/utils/supabase/server';
import { type Metadata } from 'next';
import { redirect } from 'next/navigation';

export const metadata: Metadata = {
    title: 'Onlook',
    description: 'Onlook – Create Project',
};

export default async function Layout({ children }: Readonly<{ children: React.ReactNode }>) {
    const supabase = await createClient();
    const {
        data: { session },
    } = await supabase.auth.getSession();
    if (!session) {
        redirect(Routes.LOGIN);
    }
    return <>{children}</>;
}
```

## Overview

File located at `apps/web/client/src/app/projects/import/layout.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
