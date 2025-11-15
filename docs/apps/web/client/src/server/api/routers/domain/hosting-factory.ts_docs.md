# Documentation: hosting-factory.ts

## File Metadata
- **Path**: `apps/web/client/src/server/api/routers/domain/hosting-factory.ts`
- **Type**: TypeScript
- **Size**: 510 bytes
- **Lines**: 12

## Source Preview

```ts
import { HostingProvider, type HostingProviderAdapter } from '@onlook/models';
import { FreestyleAdapter } from './adapters/freestyle';

export class HostingProviderFactory {
    static create(provider: HostingProvider = HostingProvider.FREESTYLE): HostingProviderAdapter {
        switch (provider) {
            case HostingProvider.FREESTYLE:
                return new FreestyleAdapter();
            default:
                throw new Error(`Unsupported hosting provider: ${provider}`);
        }
    }
} 
```

## Overview

File located at `apps/web/client/src/server/api/routers/domain/hosting-factory.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
