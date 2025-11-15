# Documentation: index.ts

## File Metadata
- **Path**: `packages/ai/src/tokens/index.ts`
- **Type**: TypeScript
- **Size**: 912 bytes
- **Lines**: 23

## Source Preview

```ts
import { type ChatMessage } from '@onlook/models';
import type { TextUIPart, ToolUIPart } from 'ai';
import { encode } from 'gpt-tokenizer';

export async function countTokensWithRoles(messages: ChatMessage[]): Promise<number> {
    const perMessageExtra = 4; // ~role + metadata tokens (OpenAI chat format)
    const perReplyExtra = 2; // for assistant reply priming
    let total = 0;
    for (const m of messages) {
        const content = m.parts
            .map((p) => {
                if (p.type === 'text') {
                    return (p as TextUIPart).text;
                } else if (p.type.startsWith('tool-')) {
                    return JSON.stringify((p as ToolUIPart).input); // TODO: check if this is correct
                }
                return '';
            })
            .join('');
        total += encode(content).length + perMessageExtra;
    }
    return total + perReplyExtra;
}
```

## Overview

File located at `packages/ai/src/tokens/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
