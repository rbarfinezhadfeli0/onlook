# Documentation: highlight-context.test.ts

## File Metadata
- **Path**: `packages/ai/test/contexts/highlight-context.test.ts`
- **Type**: TypeScript
- **Size**: 11988 bytes
- **Lines**: 311

## Source Preview

```ts
import { MessageContextType, type HighlightMessageContext } from '@onlook/models';
import { describe, expect, test } from 'bun:test';
import { HighlightContext } from '../../src/contexts/classes/highlight';

describe('HighlightContext', () => {
    const createMockHighlightContext = (overrides: Partial<HighlightMessageContext> = {}): HighlightMessageContext => ({
        type: MessageContextType.HIGHLIGHT,
        path: 'src/components/Button.tsx',
        start: 5,
        end: 10,
        content: 'const handleClick = () => {\n  console.log("clicked");\n};',
        displayName: 'Button.tsx',
        branchId: 'feature-branch-456',
        ...overrides,
    });

    describe('static properties', () => {
        test('should have correct context type', () => {
            expect(HighlightContext.contextType).toBe(MessageContextType.HIGHLIGHT);
        });

        test('should have correct display name', () => {
            expect(HighlightContext.displayName).toBe('Code Selection');
        });

        test('should have an icon', () => {
            expect(HighlightContext.icon).toBeDefined();
        });
    });

    describe('getPrompt', () => {
        test('should generate correct prompt format', () => {
            const context = createMockHighlightContext();
            const prompt = HighlightContext.getPrompt(context);

            expect(prompt).toContain('<path>src/components/Button.tsx#L5:L10</path>');
            expect(prompt).toContain('<branch>id: "feature-branch-456"</branch>');
            expect(prompt).toContain('```');
            expect(prompt).toContain('const handleClick = () => {');
            expect(prompt).toContain('console.log("clicked");');
        });

        test('should handle single line highlight', () => {
            const context = createMockHighlightContext({
                start: 3,
                end: 3,
                content: 'export const Button = () => <button>Click</button>;',
            });
            const prompt = HighlightContext.getPrompt(context);

            expect(prompt).toContain('#L3:L3');
            expect(prompt).toContain('export const Button = () => <button>Click</button>;');
        });

        test('should handle large line numbers', () => {
            const context = createMockHighlightContext({
                start: 1000,
                end: 1005,
            });
            const prompt = HighlightContext.getPrompt(context);

            expect(prompt).toContain('#L1000:L1005');
        });

        test('should handle empty content', () => {
            const context = createMockHighlightContext({
                content: '',
            });
            const prompt = HighlightContext.getPrompt(context);

            expect(prompt).toContain('<path>src/components/Button.tsx#L5:L10</path>');
            expect(prompt).toContain('<branch>id: "feature-branch-456"</branch>');
            expect(prompt).toContain('```');
        });

        test('should handle content with special characters', () => {
            const context = createMockHighlightContext({
                content: 'const regex = /[a-z]+/g;\nconst html = "<div>Hello & goodbye</div>";',
            });
            const prompt = HighlightContext.getPrompt(context);

            expect(prompt).toContain('/[a-z]+/g');
            expect(prompt).toContain('<div>Hello & goodbye</div>');
        });

        test('should handle path with special characters', () => {
            const context = createMockHighlightContext({
                path: 'src/components/Button & Icon.tsx',
            });
            const prompt = HighlightContext.getPrompt(context);

            expect(prompt).toContain('<path>src/components/Button & Icon.tsx#L5:L10</path>');
        });

        test('should handle branch ID with special characters', () => {
            const context = createMockHighlightContext({
                branchId: 'feature/user-auth-&-validation',
            });
            const prompt = HighlightContext.getPrompt(context);
```

## Overview

File located at `packages/ai/test/contexts/highlight-context.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
