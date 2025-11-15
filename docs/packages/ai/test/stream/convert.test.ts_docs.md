# Documentation: convert.test.ts

## File Metadata
- **Path**: `packages/ai/test/stream/convert.test.ts`
- **Type**: TypeScript
- **Size**: 15511 bytes
- **Lines**: 503

## Source Preview

```ts
import type { ChatMessage } from '@onlook/models';
import { describe, expect, test } from 'bun:test';
import {
    convertToStreamMessages,
    ensureToolCallResults,
    extractTextFromParts,
} from '../../src/stream';

function createMessage(
    id: string,
    role: 'user' | 'assistant',
    parts: ChatMessage['parts'],
    context: any[] = [],
): ChatMessage {
    return {
        id,
        role: role === 'user' ? 'user' : 'assistant',
        threadId: 't1',
        parts,
        metadata: { context, snapshots: [] },
    } as unknown as ChatMessage;
}

describe('convertToStreamMessages', () => {
    test('converts ChatMessage array to ModelMessage array', () => {
        const userMessage = createMessage('u1', 'user', [{ type: 'text', text: 'Hello' }], []);
        const assistantMessage = createMessage('a1', 'assistant', [
            { type: 'text', text: 'Hi there!' },
        ]);

        const result = convertToStreamMessages([userMessage, assistantMessage]);

        expect(result).toBeDefined();
        expect(Array.isArray(result)).toBe(true);
        expect(result.length).toBe(2);
    });

    test('preserves assistant message parts unchanged', () => {
        const assistantMessage = createMessage('a1', 'assistant', [
            { type: 'text', text: 'Found results' },
        ]);

        const result = convertToStreamMessages([assistantMessage]);
        const resultMessage = result[0];

        expect(resultMessage).toBeDefined();
        expect(resultMessage?.role).toBe('assistant');
        expect(resultMessage?.content).toBeDefined();
    });

    test('hydrates user messages with context information', () => {
        const fileCtx = (path: string, content: string) => ({
            type: 'file' as const,
            path,
            content,
            displayName: path,
        });

        const userMessage = createMessage(
            'u1',
            'user',
            [{ type: 'text', text: 'Update this file' }],
            [fileCtx('test.ts', 'console.log("test");')],
        );

        const result = convertToStreamMessages([userMessage]);
        const resultMessage = result[0];

        expect(resultMessage).toBeDefined();
        expect(resultMessage?.role).toBe('user');
        expect(resultMessage?.content).toBeDefined();
        // The content should contain the file context
        expect(resultMessage?.content).toBeDefined();
    });

    test('handles empty context arrays', () => {
        const userMessage = createMessage(
            'u1',
            'user',
            [{ type: 'text', text: 'Simple message' }],
            [],
        );

        const result = convertToStreamMessages([userMessage]);
        const resultMessage = result[0];

        expect(resultMessage).toBeDefined();
        expect(resultMessage?.role).toBe('user');
        expect(resultMessage?.content).toBeDefined();
    });

    test('handles mixed message types in sequence', () => {
        const user1 = createMessage('u1', 'user', [{ type: 'text', text: 'First question' }], []);
        const assistant1 = createMessage('a1', 'assistant', [
            { type: 'text', text: 'First answer' },
        ]);
        const user2 = createMessage('u2', 'user', [{ type: 'text', text: 'Second question' }], []);

        const result = convertToStreamMessages([user1, assistant1, user2]);
```

## Overview

File located at `packages/ai/test/stream/convert.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
