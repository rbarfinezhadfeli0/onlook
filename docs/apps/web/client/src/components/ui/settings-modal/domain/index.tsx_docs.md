# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/components/ui/settings-modal/domain/index.tsx`
- **Type**: TypeScript
- **Size**: 686 bytes
- **Lines**: 25

## Source Preview

```tsx
import { Separator } from '@onlook/ui/separator';
import { observer } from 'mobx-react-lite';
import { CustomDomain } from './custom';
import { DangerZone } from './danger-zone';
import { PreviewDomain } from './preview';

export const DomainTab = observer(() => {
    return (
        <div className="flex flex-col gap-2">
            <div className="p-6">
                <PreviewDomain />
            </div>
            <Separator />
            <div className="p-6">
                <CustomDomain />
            </div>
            <Separator />
            <div className="p-6">
                <DangerZone />
            </div>
        </div>
    );
});

export default DomainTab;
```

## Overview

File located at `apps/web/client/src/components/ui/settings-modal/domain/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
