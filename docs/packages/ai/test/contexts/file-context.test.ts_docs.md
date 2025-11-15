# Documentation: file-context.test.ts

## File Metadata
- **Path**: `packages/ai/test/contexts/file-context.test.ts`
- **Type**: TypeScript
- **Size**: 10923 bytes
- **Lines**: 277

## Source Preview

```ts
import { MessageContextType, type FileMessageContext, type HighlightMessageContext } from '@onlook/models';
import { describe, expect, test } from 'bun:test';
import { FileContext } from '../../src/contexts/classes/file';

describe('FileContext', () => {
    const createMockFileContext = (overrides: Partial<FileMessageContext> = {}): FileMessageContext => ({
        type: MessageContextType.FILE,
        path: 'src/components/Button.tsx',
        content: 'export const Button = () => <button>Click me</button>;',
        displayName: 'Button.tsx',
        branchId: 'main-branch-123',
        ...overrides,
    });

    const createMockHighlightContext = (overrides: Partial<HighlightMessageContext> = {}): HighlightMessageContext => ({
        type: MessageContextType.HIGHLIGHT,
        path: 'src/components/Button.tsx',
        start: 1,
        end: 2,
        content: 'export const Button',
        displayName: 'Button.tsx',
        branchId: 'main-branch-123',
        ...overrides,
    });

    describe('static properties', () => {
        test('should have correct context type', () => {
            expect(FileContext.contextType).toBe(MessageContextType.FILE);
        });

        test('should have correct display name', () => {
            expect(FileContext.displayName).toBe('File');
        });

        test('should have an icon', () => {
            expect(FileContext.icon).toBeDefined();
        });
    });

    describe('getPrompt', () => {
        test('should generate correct prompt format for TypeScript file', () => {
            const context = createMockFileContext();
            const prompt = FileContext.getPrompt(context);

            expect(prompt).toContain('<path>src/components/Button.tsx</path>');
            expect(prompt).toContain('<branch>id: "main-branch-123"</branch>');
            expect(prompt).toContain('```tsx');
            expect(prompt).toContain('export const Button = () => <button>Click me</button>;');
            expect(prompt).toContain('```');
        });

        test('should generate correct prompt format for JavaScript file', () => {
            const context = createMockFileContext({
                path: 'utils/helper.js',
                content: 'function helper() { return true; }',
            });
            const prompt = FileContext.getPrompt(context);

            expect(prompt).toContain('<path>utils/helper.js</path>');
            expect(prompt).toContain('```js');
            expect(prompt).toContain('function helper() { return true; }');
        });

        test('should generate correct prompt format for file without extension', () => {
            const context = createMockFileContext({
                path: 'README',
                content: '# Project README',
            });
            const prompt = FileContext.getPrompt(context);

            expect(prompt).toContain('<path>README</path>');
            expect(prompt).toContain('```');
            expect(prompt).toContain('# Project README');
        });

        test('should handle empty content', () => {
            const context = createMockFileContext({
                content: '',
            });
            const prompt = FileContext.getPrompt(context);

            expect(prompt).toContain('<path>src/components/Button.tsx</path>');
            expect(prompt).toContain('<branch>id: "main-branch-123"</branch>');
            expect(prompt).toContain('```tsx');
            expect(prompt).toContain('```');
        });

        test('should handle content with special characters', () => {
            const context = createMockFileContext({
                content: 'const message = "Hello & welcome to <our> site!";',
            });
            const prompt = FileContext.getPrompt(context);

            expect(prompt).toContain('const message = "Hello & welcome to <our> site!";');
        });

        test('should handle very long file paths', () => {
            const context = createMockFileContext({
                path: 'src/very/deep/nested/folder/structure/with/many/levels/Component.tsx',
            });
```

## Overview

File located at `packages/ai/test/contexts/file-context.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
