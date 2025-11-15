# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/server/api/routers/chat/index.ts`
- **Type**: TypeScript
- **Size**: 345 bytes
- **Lines**: 10

## Source Preview

```ts
import { createTRPCRouter } from "../../trpc";
import { conversationRouter } from "./conversation";
import { messageRouter } from "./message";
import { suggestionsRouter } from "./suggestion";

export const chatRouter = createTRPCRouter({
    conversation: conversationRouter,
    message: messageRouter,
    suggestions: suggestionsRouter,
});
```

## Overview

File located at `apps/web/client/src/server/api/routers/chat/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
