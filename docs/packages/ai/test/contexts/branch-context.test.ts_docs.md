# Documentation: branch-context.test.ts

## File Metadata
- **Path**: `packages/ai/test/contexts/branch-context.test.ts`
- **Type**: TypeScript
- **Size**: 13257 bytes
- **Lines**: 336

## Source Preview

```ts
import { MessageContextType, type Branch, type BranchMessageContext } from '@onlook/models';
import { describe, expect, test } from 'bun:test';
import { BranchContext } from '../../src/contexts/classes/branch';

describe('BranchContext', () => {
    const createMockBranch = (overrides: Partial<Branch> = {}): Branch => ({
        id: 'branch-123',
        projectId: 'project-456',
        name: 'feature/user-authentication',
        description: 'Implement user login and registration system',
        createdAt: new Date('2024-01-01T00:00:00Z'),
        updatedAt: new Date('2024-01-02T00:00:00Z'),
        isDefault: false,
        git: {
            branch: 'feature/user-auth',
            commitSha: 'abc123def456',
            repoUrl: 'https://github.com/example/repo.git',
        },
        sandbox: {
            id: 'sandbox-789',
        },
        ...overrides,
    });

    const createMockBranchContext = (overrides: Partial<BranchMessageContext> = {}): BranchMessageContext => ({
        type: MessageContextType.BRANCH,
        content: 'Working on user authentication flow with OAuth integration',
        displayName: 'Authentication Branch',
        branch: createMockBranch(),
        ...overrides,
    });

    describe('static properties', () => {
        test('should have correct context type', () => {
            expect(BranchContext.contextType).toBe(MessageContextType.BRANCH);
        });

        test('should have correct display name', () => {
            expect(BranchContext.displayName).toBe('Branch');
        });

        test('should have an icon', () => {
            expect(BranchContext.icon).toBeDefined();
        });
    });

    describe('getPrompt', () => {
        test('should generate correct prompt format', () => {
            const context = createMockBranchContext();
            const prompt = BranchContext.getPrompt(context);

            expect(prompt).toContain('Branch: feature/user-authentication (branch-123)');
            expect(prompt).toContain('Description: Working on user authentication flow with OAuth integration');
        });

        test('should handle branch with null description', () => {
            const context = createMockBranchContext({
                branch: createMockBranch({ description: null }),
                content: 'Main development branch',
            });
            const prompt = BranchContext.getPrompt(context);

            expect(prompt).toContain('Branch: feature/user-authentication (branch-123)');
            expect(prompt).toContain('Description: Main development branch');
        });

        test('should handle empty content', () => {
            const context = createMockBranchContext({
                content: '',
            });
            const prompt = BranchContext.getPrompt(context);

            expect(prompt).toContain('Branch: feature/user-authentication (branch-123)');
            expect(prompt).toContain('Description: ');
        });

        test('should handle branch with special characters in name', () => {
            const context = createMockBranchContext({
                branch: createMockBranch({
                    name: 'fix/bug-&-improvement-#123',
                    id: 'branch-special-456',
                }),
            });
            const prompt = BranchContext.getPrompt(context);

            expect(prompt).toContain('Branch: fix/bug-&-improvement-#123 (branch-special-456)');
        });

        test('should handle very long branch names', () => {
            const longName = 'feature/very-long-branch-name-that-describes-complex-functionality-in-great-detail';
            const context = createMockBranchContext({
                branch: createMockBranch({ name: longName }),
            });
            const prompt = BranchContext.getPrompt(context);

            expect(prompt).toContain(`Branch: ${longName} (branch-123)`);
        });

        test('should handle multiline content description', () => {
            const context = createMockBranchContext({
```

## Overview

File located at `packages/ai/test/contexts/branch-context.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
