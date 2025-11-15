# Documentation: fork.ts

## File Metadata
- **Path**: `apps/web/client/src/server/api/routers/publish/helpers/fork.ts`
- **Type**: TypeScript
- **Size**: 1019 bytes
- **Lines**: 31

## Source Preview

```ts
import { CodeProvider, createCodeProviderClient, getStaticCodeProvider, type Provider } from '@onlook/code-provider';

export async function forkBuildSandbox(
    sandboxId: string,
    userId: string,
    deploymentId: string,
): Promise<{ provider: Provider; sandboxId: string }> {
    const CodesandboxProvider = await getStaticCodeProvider(CodeProvider.CodeSandbox);
    const project = await CodesandboxProvider.createProject({
        source: 'template',
        id: sandboxId,
        title: 'Deployment Fork of ' + sandboxId,
        description: 'Forked sandbox for deployment',
        tags: ['deployment', 'preview', userId, deploymentId],
    });

    const forkedProvider = await createCodeProviderClient(CodeProvider.CodeSandbox, {
        providerOptions: {
            codesandbox: {
                sandboxId: project.id,
                userId,
                initClient: true,
            },
        },
    });

    return {
        provider: forkedProvider,
        sandboxId: project.id,
    };
}
```

## Overview

File located at `apps/web/client/src/server/api/routers/publish/helpers/fork.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
