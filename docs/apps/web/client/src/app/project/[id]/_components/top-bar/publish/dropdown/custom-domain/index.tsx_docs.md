# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/top-bar/publish/dropdown/custom-domain/index.tsx`
- **Type**: TypeScript
- **Size**: 674 bytes
- **Lines**: 23

## Source Preview

```tsx
import { observer } from 'mobx-react-lite';
import { DomainSection } from './domain';
import { NoCustomDomain } from './no-domain';
import { CustomDomainProvider, useCustomDomainContext } from './provider';

export const CustomDomainSection = observer(() => {
    return (
        <CustomDomainProvider>
            <Section />
        </CustomDomainProvider>
    );
});

export const Section = () => {
    const { customDomain } = useCustomDomainContext();
    return (
        <div className="p-4 flex flex-col items-center gap-2">
            {customDomain?.url
                ? <DomainSection />
                : <NoCustomDomain />
            }
        </div>
    )
}
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/top-bar/publish/dropdown/custom-domain/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
