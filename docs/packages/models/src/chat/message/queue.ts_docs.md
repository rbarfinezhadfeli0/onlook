# Documentation: queue.ts

## File Metadata
- **Path**: `packages/models/src/chat/message/queue.ts`
- **Type**: TypeScript
- **Size**: 235 bytes
- **Lines**: 10

## Source Preview

```ts
import type { ChatType } from '../type';
import type { MessageContext } from './context';

export interface QueuedMessage {
    id: string;
    content: string;
    type: ChatType;
    timestamp: Date;
    context: MessageContext[];
}
```

## Overview

File located at `packages/models/src/chat/message/queue.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
