# Documentation: index.ts

## File Metadata
- **Path**: `packages/models/src/chat/conversation/index.ts`
- **Type**: TypeScript
- **Size**: 325 bytes
- **Lines**: 16

## Source Preview

```ts
import type { ChatSuggestion } from '../suggestion';

export enum AgentType {
    ROOT = "root",
    USER = "user",
}

export interface ChatConversation {
    id: string;
    agentType: AgentType;
    title: string | null;
    projectId: string;
    createdAt: Date;
    updatedAt: Date;
    suggestions: ChatSuggestion[];
}
```

## Overview

File located at `packages/models/src/chat/conversation/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
