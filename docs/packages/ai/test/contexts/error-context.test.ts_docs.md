# Documentation: error-context.test.ts

## File Metadata
- **Path**: `packages/ai/test/contexts/error-context.test.ts`
- **Type**: TypeScript
- **Size**: 12619 bytes
- **Lines**: 311

## Source Preview

```ts
import { MessageContextType, type ErrorMessageContext } from '@onlook/models';
import { describe, expect, test } from 'bun:test';
import { ErrorContext } from '../../src/contexts/classes/error';

describe('ErrorContext', () => {
    const createMockErrorContext = (overrides: Partial<ErrorMessageContext> = {}): ErrorMessageContext => ({
        type: MessageContextType.ERROR,
        content: 'TypeError: Cannot read property "length" of undefined\n    at Button.tsx:15:20\n    at render',
        displayName: 'Runtime Error',
        branchId: 'main-branch-123',
        ...overrides,
    });

    describe('static properties', () => {
        test('should have correct context type', () => {
            expect(ErrorContext.contextType).toBe(MessageContextType.ERROR);
        });

        test('should have correct display name', () => {
            expect(ErrorContext.displayName).toBe('Error');
        });

        test('should have an icon', () => {
            expect(ErrorContext.icon).toBeDefined();
        });
    });

    describe('getPrompt', () => {
        test('should generate correct prompt format', () => {
            const context = createMockErrorContext();
            const prompt = ErrorContext.getPrompt(context);

            expect(prompt).toContain('<branch>id: "main-branch-123"</branch>');
            expect(prompt).toContain('<error>');
            expect(prompt).toContain('TypeError: Cannot read property "length" of undefined');
            expect(prompt).toContain('at Button.tsx:15:20');
            expect(prompt).toContain('</error>');
        });

        test('should handle single line error', () => {
            const context = createMockErrorContext({
                content: 'SyntaxError: Unexpected token',
            });
            const prompt = ErrorContext.getPrompt(context);

            expect(prompt).toContain('<error>SyntaxError: Unexpected token</error>');
        });

        test('should handle empty error content', () => {
            const context = createMockErrorContext({
                content: '',
            });
            const prompt = ErrorContext.getPrompt(context);

            expect(prompt).toContain('<branch>id: "main-branch-123"</branch>');
            expect(prompt).toContain('<error></error>');
        });

        test('should handle error with special characters', () => {
            const context = createMockErrorContext({
                content: 'Error: Invalid character "&" in component <Button>',
            });
            const prompt = ErrorContext.getPrompt(context);

            expect(prompt).toContain('Invalid character "&" in component <Button>');
        });

        test('should handle multiline stack trace', () => {
            const context = createMockErrorContext({
                content: `Error: Network request failed
    at fetch (http://localhost:3000/api/data:1:1)
    at async getData (/src/utils/api.ts:25:5)
    at async Component (/src/components/DataDisplay.tsx:12:3)`,
            });
            const prompt = ErrorContext.getPrompt(context);

            expect(prompt).toContain('Network request failed');
            expect(prompt).toContain('at fetch (http://localhost:3000/api/data:1:1)');
            expect(prompt).toContain('at async getData');
        });

        test('should handle empty branch ID', () => {
            const context = createMockErrorContext({
                branchId: '',
            });
            const prompt = ErrorContext.getPrompt(context);

            expect(prompt).toContain('<branch>id: ""</branch>');
        });

        test('should handle branch ID with special characters', () => {
            const context = createMockErrorContext({
                branchId: 'feature/fix-bug-&-improve',
            });
            const prompt = ErrorContext.getPrompt(context);

            expect(prompt).toContain('<branch>id: "feature/fix-bug-&-improve"</branch>');
        });

        test('should handle very long error messages', () => {
```

## Overview

File located at `packages/ai/test/contexts/error-context.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
