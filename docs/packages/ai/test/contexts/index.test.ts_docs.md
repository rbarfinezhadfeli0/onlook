# Documentation: index.test.ts

## File Metadata
- **Path**: `packages/ai/test/contexts/index.test.ts`
- **Type**: TypeScript
- **Size**: 17352 bytes
- **Lines**: 433

## Source Preview

```ts
import {
    MessageContextType,
    type MessageContext,
    type FileMessageContext,
    type HighlightMessageContext,
    type ErrorMessageContext,
    type BranchMessageContext,
    type ImageMessageContext,
    type AgentRuleMessageContext,
    type Branch,
} from '@onlook/models';
import { describe, expect, test } from 'bun:test';
import { v4 as uuidv4 } from 'uuid';
import {
    getContextPrompt,
    getContextLabel,
    getContextClass,
    FileContext,
    HighlightContext,
    ErrorContext,
    BranchContext,
    ImageContext,
    AgentRuleContext,
} from '../../src/contexts';

describe('Context Index', () => {
    const createMockBranch = (): Branch => ({
        id: 'test-branch-id',
        projectId: 'test-project-id',
        name: 'test-branch',
        description: 'Test branch description',
        createdAt: new Date(),
        updatedAt: new Date(),
        isDefault: false,
        git: null,
        sandbox: { id: 'test-sandbox' },
    });

    const createMockContexts = () => ({
        file: {
            type: MessageContextType.FILE,
            path: 'src/test.ts',
            content: 'console.log("test");',
            displayName: 'test.ts',
            branchId: 'branch-123',
        } as FileMessageContext,
        
        highlight: {
            type: MessageContextType.HIGHLIGHT,
            path: 'src/test.ts',
            start: 1,
            end: 5,
            content: 'console.log("test");',
            displayName: 'test.ts',
            branchId: 'branch-123',
        } as HighlightMessageContext,
        
        error: {
            type: MessageContextType.ERROR,
            content: 'TypeError: Cannot read property',
            displayName: 'Runtime Error',
            branchId: 'branch-123',
        } as ErrorMessageContext,
        
        branch: {
            type: MessageContextType.BRANCH,
            content: 'Working on feature implementation',
            displayName: 'Feature Branch',
            branch: createMockBranch(),
        } as BranchMessageContext,
        
        image: {
            type: MessageContextType.IMAGE,
            content: 'data:image/png;base64,test-data',
            displayName: 'screenshot.png',
            mimeType: 'image/png',
            id: uuidv4(),
        } as ImageMessageContext,
        
        agentRule: {
            type: MessageContextType.AGENT_RULE,
            content: '# Project Rules\nUse TypeScript',
            displayName: 'CLAUDE.md',
            path: '/project/CLAUDE.md',
        } as AgentRuleMessageContext,
    });

    describe('getContextPrompt', () => {
        test('should route to correct context class for FILE type', () => {
            const contexts = createMockContexts();
            const prompt = getContextPrompt(contexts.file);

            expect(prompt).toContain('<path>src/test.ts</path>');
            expect(prompt).toContain('<branch>id: "branch-123"</branch>');
            expect(prompt).toContain('```ts');
            expect(prompt).toContain('console.log("test");');
        });

        test('should route to correct context class for HIGHLIGHT type', () => {
            const contexts = createMockContexts();
```

## Overview

File located at `packages/ai/test/contexts/index.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
