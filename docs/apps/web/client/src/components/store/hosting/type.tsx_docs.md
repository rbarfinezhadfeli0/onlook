# Documentation: type.tsx

## File Metadata
- **Path**: `apps/web/client/src/components/store/hosting/type.tsx`
- **Type**: TypeScript
- **Size**: 855 bytes
- **Lines**: 35

## Source Preview

```tsx
'use client';

import { DeploymentType } from '@onlook/models';
import { useHostingContext } from './provider';

export function useHostingType(type: DeploymentType) {
    const context = useHostingContext();

    const deployment = context.deployments[type];
    const isDeploying = context.isDeploying(type);

    const publish = async (params: Omit<Parameters<typeof context.publish>[0], 'type'>) => {
        return context.publish({ ...params, type });
    };

    const unpublish = async (projectId: string) => {
        return context.unpublish(projectId, type);
    };

    const refetch = () => {
        context.refetch(type);
    };

    const cancel = async () => {
        return context.cancel(type);
    };

    return {
        deployment,
        isDeploying,
        publish,
        unpublish,
        refetch,
        cancel,
    };
} 
```

## Overview

File located at `apps/web/client/src/components/store/hosting/type.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
