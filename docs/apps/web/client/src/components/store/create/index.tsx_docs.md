# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/components/store/create/index.tsx`
- **Type**: TypeScript
- **Size**: 657 bytes
- **Lines**: 22

## Source Preview

```tsx
import { createContext, useContext, useState } from 'react';
import { CreateManager } from './manager';

const CreateContext = createContext<CreateManager | null>(null);

export const useCreateManager = () => {
    const ctx = useContext(CreateContext);
    if (!ctx) throw new Error('useCreateManager must be inside CreateManagerProvider');
    return ctx;
};

export const CreateManagerProvider = ({ children }: {
    children: React.ReactNode,
}) => {
    const [createManager] = useState(() => new CreateManager());

    return (
        <CreateContext.Provider value={createManager} >
            {children}
        </CreateContext.Provider>
    );
};
```

## Overview

File located at `apps/web/client/src/components/store/create/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
