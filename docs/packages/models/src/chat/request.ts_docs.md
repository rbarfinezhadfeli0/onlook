# Documentation: request.ts

## File Metadata
- **Path**: `packages/models/src/chat/request.ts`
- **Type**: TypeScript
- **Size**: 486 bytes
- **Lines**: 22

## Source Preview

```ts
import type { ModelMessage } from 'ai';

export enum StreamRequestType {
    CHAT = 'chat',
    CREATE = 'create',
    ERROR_FIX = 'error-fix',
    SUGGESTIONS = 'suggestions',
    SUMMARY = 'summary',
}

export type StreamRequest = {
    messages: ModelMessage[];
    systemPrompt: string;
    requestType: StreamRequestType;
    useAnalytics: boolean;
};

export type StreamRequestV2 = {
    messages: ModelMessage[];
    requestType: StreamRequestType;
    useAnalytics: boolean;
};
```

## Overview

File located at `packages/models/src/chat/request.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
