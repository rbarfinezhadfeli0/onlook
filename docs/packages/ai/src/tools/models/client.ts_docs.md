# Documentation: client.ts

## File Metadata
- **Path**: `packages/ai/src/tools/models/client.ts`
- **Type**: TypeScript
- **Size**: 330 bytes
- **Lines**: 8

## Source Preview

```ts
import type { EditorEngine } from '@onlook/web-client/src/components/store/editor/engine';
import { BaseTool } from './base';

export abstract class ClientTool extends BaseTool {
    /**
     * Handle the tool execution on the client side
     */
    abstract handle(input: object, editorEngine: EditorEngine): Promise<unknown>;
}
```

## Overview

File located at `packages/ai/src/tools/models/client.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
