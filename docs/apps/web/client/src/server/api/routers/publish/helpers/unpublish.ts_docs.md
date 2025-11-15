# Documentation: unpublish.ts

## File Metadata
- **Path**: `apps/web/client/src/server/api/routers/publish/helpers/unpublish.ts`
- **Type**: TypeScript
- **Size**: 1392 bytes
- **Lines**: 48

## Source Preview

```ts
import { type Deployment, type DrizzleDb } from '@onlook/db';
import {
    DeploymentStatus
} from '@onlook/models';
import { TRPCError } from '@trpc/server';
import { deployFreestyle } from './deploy';
import { updateDeployment } from './helpers';

export const unpublish = async (db: DrizzleDb, deployment: Deployment, urls: string[]) => {
    if (!deployment) {
        throw new TRPCError({
            code: 'BAD_REQUEST',
            message: 'Deployment not found',
        });
    }
    updateDeployment(db, {
        id: deployment.id,
        status: DeploymentStatus.IN_PROGRESS,
        message: 'Unpublishing project...',
        progress: 20,
        envVars: deployment.envVars ?? {},
    });

    try {
        await deployFreestyle({
            files: {},
            urls,
            envVars: {},
        });

        updateDeployment(db, {
            id: deployment.id,
            status: DeploymentStatus.COMPLETED,
            message: 'Project unpublished!',
            progress: 100,
            envVars: deployment.envVars ?? {},
        });
    } catch (error) {
        updateDeployment(db, {
            id: deployment.id,
            status: DeploymentStatus.FAILED,
            error: error instanceof Error ? error.message : 'Unknown error',
            progress: 100,
            envVars: deployment.envVars ?? {},
        });
        throw error;
    }
}
```

## Overview

File located at `apps/web/client/src/server/api/routers/publish/helpers/unpublish.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
