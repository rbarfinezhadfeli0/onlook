# Documentation: chat-context.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/chat-input/chat-context.tsx`
- **Type**: TypeScript
- **Size**: 1513 bytes
- **Lines**: 48

## Source Preview

```tsx
'use client';

import { MODEL_MAX_TOKENS, OPENROUTER_MODELS } from '@onlook/models';
import {
    Context,
    ContextCacheUsage,
    ContextContent,
    ContextContentBody,
    ContextContentFooter,
    ContextContentHeader,
    ContextInputUsage,
    ContextOutputUsage,
    ContextReasoningUsage,
    ContextTrigger
} from '@onlook/ui/ai-elements/context';
import type { LanguageModelUsage } from 'ai';
import { useMemo } from 'react';

export const ChatContextWindow = ({ usage }: { usage: LanguageModelUsage }) => {
    const showCost = false;
    // Hardcoded for now, but should be dynamic based on the model used
    const maxTokens = MODEL_MAX_TOKENS[OPENROUTER_MODELS.CLAUDE_4_5_SONNET];
    const usedTokens = useMemo(() => {
        if (!usage) return 0;
        const input = usage.inputTokens ?? 0;
        const cached = usage.cachedInputTokens ?? 0;
        return input + cached;
    }, [usage]);

    return (
        <Context
            maxTokens={maxTokens}
            usedTokens={usedTokens}
            usage={usage}
        >
            <ContextTrigger />
            <ContextContent>
                <ContextContentHeader />
                <ContextContentBody>
                    <ContextInputUsage />
                    <ContextOutputUsage />
                    <ContextReasoningUsage />
                    <ContextCacheUsage />
                </ContextContentBody>
                {showCost && <ContextContentFooter />}
            </ContextContent>
        </Context>
    );
};
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/chat-input/chat-context.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
