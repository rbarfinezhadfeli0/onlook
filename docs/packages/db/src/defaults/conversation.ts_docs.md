# Documentation: conversation.ts

## File Metadata
- **Path**: `packages/db/src/defaults/conversation.ts`
- **Type**: TypeScript
- **Size**: 457 bytes
- **Lines**: 15

## Source Preview

```ts
import type { Conversation as DbConversation } from '@onlook/db';
import { AgentType } from '@onlook/models';
import { v4 as uuidv4 } from 'uuid';

export const createDefaultConversation = (projectId: string): DbConversation => {
    return {
        id: uuidv4(),
        projectId,
        createdAt: new Date(),
        updatedAt: new Date(),
        displayName: 'New Conversation',
        suggestions: [],
        agentType: AgentType.ROOT,
    };
};
```

## Overview

File located at `packages/db/src/defaults/conversation.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
