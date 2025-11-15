# Documentation: write-file.ts

## File Metadata
- **Path**: `packages/code-provider/src/providers/codesandbox/utils/write-file.ts`
- **Type**: TypeScript
- **Size**: 887 bytes
- **Lines**: 23

## Source Preview

```ts
import { WebSocketSession } from '@codesandbox/sdk';
import { normalizePath } from '@onlook/utility';
import type { WriteFileInput, WriteFileOutput } from '../../../types';

export async function writeFile(
    client: WebSocketSession,
    { args }: WriteFileInput,
): Promise<WriteFileOutput> {
    const normalizedPath = normalizePath(args.path);
    try {
        if (typeof args.content === 'string') {
            await client.fs.writeTextFile(normalizedPath, args.content);
        } else if (args.content instanceof Uint8Array) {
            await client.fs.writeFile(normalizedPath, args.content);
        } else {
            throw new Error(`Invalid content type ${typeof args.content}`);
        }
        return { success: true };
    } catch (error) {
        console.error(`Error writing remote file ${normalizedPath}:`, error);
        return { success: false };
    }
}
```

## Overview

File located at `packages/code-provider/src/providers/codesandbox/utils/write-file.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
