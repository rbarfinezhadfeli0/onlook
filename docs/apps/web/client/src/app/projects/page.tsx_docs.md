# Documentation: page.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/page.tsx`
- **Type**: TypeScript
- **Size**: 895 bytes
- **Lines**: 24

## Source Preview

```tsx
'use client';

import { SubscriptionModal } from '@/components/ui/pricing-modal';
import { NonProjectSettingsModal } from '@/components/ui/settings-modal/non-project';
import { observer } from 'mobx-react-lite';
import { useState } from 'react';
import { SelectProject } from './_components/select';
import { TopBar } from './_components/top-bar';

const Page = observer(() => {
    const [searchQuery, setSearchQuery] = useState('');
    return (
        <div className="w-screen h-screen flex flex-col">
            <TopBar searchQuery={searchQuery} onSearchChange={setSearchQuery} />
            <div className="flex justify-center w-full h-full overflow-y-auto overflow-x-visible">
                <SelectProject externalSearchQuery={searchQuery} />
            </div>
            <SubscriptionModal />
            <NonProjectSettingsModal />
        </div>
    );
});

export default Page;
```

## Overview

File located at `apps/web/client/src/app/projects/page.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
