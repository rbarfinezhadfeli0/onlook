# Documentation: conversation.ts

## File Metadata
- **Path**: `packages/db/src/mappers/chat/conversation.ts`
- **Type**: TypeScript
- **Size**: 752 bytes
- **Lines**: 21

## Source Preview

```ts
import type { Conversation as DbConversation } from "@onlook/db";
import { AgentType, type ChatConversation } from "@onlook/models";

export const fromDbConversation = (conversation: DbConversation): ChatConversation => {
    return {
        ...conversation,
        title: conversation.displayName || null,
        agentType: conversation.agentType || AgentType.ROOT,
        suggestions: conversation.suggestions || [],
    }
}

export const toDbConversation = (conversation: ChatConversation): DbConversation => {
    return {
        ...conversation,
        projectId: conversation.projectId,
        displayName: conversation.title || null,
        agentType: conversation.agentType,
        suggestions: conversation.suggestions || [],
    }
}
```

## Overview

File located at `packages/db/src/mappers/chat/conversation.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
