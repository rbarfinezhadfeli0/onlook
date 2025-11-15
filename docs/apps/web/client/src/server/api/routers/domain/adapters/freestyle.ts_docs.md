# Documentation: freestyle.ts

## File Metadata
- **Path**: `apps/web/client/src/server/api/routers/domain/adapters/freestyle.ts`
- **Type**: TypeScript
- **Size**: 1215 bytes
- **Lines**: 41

## Source Preview

```ts
import type { FreestyleDeployWebSuccessResponseV2 } from 'freestyle-sandboxes';
import { initializeFreestyleSdk } from '../freestyle';
import type {
    HostingProviderAdapter,
    DeploymentRequest,
    DeploymentResponse
} from '@onlook/models';

export class FreestyleAdapter implements HostingProviderAdapter {
    async deploy(request: DeploymentRequest): Promise<DeploymentResponse> {
        const sdk = initializeFreestyleSdk();
        
        const res = await sdk.deployWeb(
            {
                files: request.files,
                kind: 'files',
            },
            request.config
        );
        
        const freestyleResponse = res as {
            message?: string;
            error?: {
                message: string;
            };
            data?: FreestyleDeployWebSuccessResponseV2;
        };
        
        if (freestyleResponse.error) {
            throw new Error(
                freestyleResponse.error.message || 
                freestyleResponse.message || 
                'Unknown error'
            );
        }
        
        return {
            deploymentId: freestyleResponse.data?.deploymentId ?? '',
            success: true
        };
    }
} 
```

## Overview

File located at `apps/web/client/src/server/api/routers/domain/adapters/freestyle.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
