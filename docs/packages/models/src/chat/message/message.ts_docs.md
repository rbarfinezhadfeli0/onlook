# Documentation: message.ts

## File Metadata
- **Path**: `packages/models/src/chat/message/message.ts`
- **Type**: TypeScript
- **Size**: 740 bytes
- **Lines**: 19

## Source Preview

```ts
import type { ChatTools } from '@onlook/ai';
import type { FinishReason, JSONValue, LanguageModelUsage, UIMessage, UIMessagePart } from 'ai';
import type { MessageCheckpoints } from './checkpoint';
import type { MessageContext } from './context';

export type ChatMetadata = {
    createdAt: Date;
    conversationId: string;
    context: MessageContext[];
    checkpoints: MessageCheckpoints[];
    finishReason?: FinishReason;
    usage?: LanguageModelUsage;
    error?: string;
};

export type ChatProviderMetadata = Record<string, Record<string, JSONValue>>;
export type ChatDataPart = {};
export type ChatMessagePart = UIMessagePart<ChatDataPart, ChatTools>;
export type ChatMessage = UIMessage<ChatMetadata, ChatDataPart, ChatTools>;
```

## Overview

File located at `packages/models/src/chat/message/message.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
