# Documentation: list-files.ts

## File Metadata
- **Path**: `packages/code-provider/src/providers/codesandbox/utils/list-files.ts`
- **Type**: TypeScript
- **Size**: 473 bytes
- **Lines**: 17

## Source Preview

```ts
import { WebSocketSession } from '@codesandbox/sdk';
import type { ListFilesInput, ListFilesOutput } from '../../../types';

export async function listFiles(
    client: WebSocketSession,
    { args }: ListFilesInput,
): Promise<ListFilesOutput> {
    const files = await client.fs.readdir(args.path);

    return {
        files: files.map((file) => ({
            name: file.name,
            type: file.type,
            isSymlink: file.isSymlink,
        })),
    };
}
```

## Overview

File located at `packages/code-provider/src/providers/codesandbox/utils/list-files.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
