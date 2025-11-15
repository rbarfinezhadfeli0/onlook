# Documentation: preferences-tab.tsx

## File Metadata
- **Path**: `apps/web/client/src/components/ui/settings-modal/preferences-tab.tsx`
- **Type**: TypeScript
- **Size**: 273 bytes
- **Lines**: 9

## Source Preview

```tsx
import { observer } from 'mobx-react-lite';
import { UserDeleteSection } from './user-delete-section';

export const PreferencesTab = observer(() => {
    return (
        <div className="flex flex-col gap-8 p-6">
            <UserDeleteSection />
        </div>
    );
});
```

## Overview

File located at `apps/web/client/src/components/ui/settings-modal/preferences-tab.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
