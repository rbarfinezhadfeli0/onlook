# Documentation: page.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/invitation/[id]/page.tsx`
- **Type**: TypeScript
- **Size**: 205 bytes
- **Lines**: 6

## Source Preview

```tsx
import { Main } from './_components/main';

export default async function Page({ params }: { params: Promise<{ id: string }> }) {
    const id = (await params).id;
    return <Main invitationId={id} />;
}
```

## Overview

File located at `apps/web/client/src/app/invitation/[id]/page.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
