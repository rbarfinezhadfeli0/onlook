# Documentation: assistant-message.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/chat-messages/assistant-message.tsx`
- **Type**: TypeScript
- **Size**: 688 bytes
- **Lines**: 19

## Source Preview

```tsx
import type { ChatMessage } from '@onlook/models';
import { observer } from 'mobx-react-lite';
import { memo } from 'react';
import { MessageContent } from './message-content';

const AssistantMessageComponent = ({ message, isStreaming }: { message: ChatMessage, isStreaming: boolean }) => {
    return (
        <div className="px-4 py-2 text-small content-start flex flex-col text-wrap gap-2">
            <MessageContent
                messageId={message.id}
                parts={message.parts}
                applied={false}
                isStream={isStreaming}
            />
        </div>
    );
};

export const AssistantMessage = memo(observer(AssistantMessageComponent));
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/chat-messages/assistant-message.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
