# Documentation: sent-context-pill.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/context-pills/sent-context-pill.tsx`
- **Type**: TypeScript
- **Size**: 489 bytes
- **Lines**: 14

## Source Preview

```tsx
import { type MessageContext } from '@onlook/models/chat';
import { getContextIcon, getTruncatedName } from './helpers';

export function SentContextPill({ context }: { context: MessageContext }) {
    return (
        <span
            className="flex flex-row gap-0.5 text-xs items-center select-none"
            key={context.displayName}
        >
            {getContextIcon(context)}
            <span className="truncate">{getTruncatedName(context)}</span>
        </span>
    );
}
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/context-pills/sent-context-pill.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
