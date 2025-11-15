# Documentation: stream-message.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/chat-messages/stream-message.tsx`
- **Type**: TypeScript
- **Size**: 491 bytes
- **Lines**: 15

## Source Preview

```tsx
import { type ChatMessage } from '@onlook/models';
import { MessageContent } from './message-content';

export const StreamMessage = ({ message }: { message: ChatMessage }) => {
    return (
        <div className="px-4 pt-2 text-small content-start flex flex-col text-wrap gap-2">
            <MessageContent
                messageId={message.id}
                parts={message.parts}
                applied={false}
                isStream={true}
            />
        </div>
    );
};
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/chat-messages/stream-message.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
