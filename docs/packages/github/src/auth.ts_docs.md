# Documentation: auth.ts

## File Metadata
- **Path**: `packages/github/src/auth.ts`
- **Type**: TypeScript
- **Size**: 713 bytes
- **Lines**: 21

## Source Preview

```ts
import { createAppAuth } from '@octokit/auth-app';
import { Octokit } from '@octokit/rest';
import { getGitHubAppConfig } from './config';

/**
 * Create an authenticated Octokit instance for a specific installation
 */
export function createInstallationOctokit(installationId: string): Octokit {
    const config = getGitHubAppConfig();
    if (!installationId || installationId.trim() === '') {
        throw new Error('Installation ID is required and cannot be empty.');
    }

    return new Octokit({
        authStrategy: createAppAuth,
        auth: {
            appId: config.appId,
            privateKey: config.privateKey,
            installationId: parseInt(installationId, 10),
        },
    });
}
```

## Overview

File located at `packages/github/src/auth.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
