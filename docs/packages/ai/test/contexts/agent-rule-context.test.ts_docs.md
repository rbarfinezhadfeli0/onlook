# Documentation: agent-rule-context.test.ts

## File Metadata
- **Path**: `packages/ai/test/contexts/agent-rule-context.test.ts`
- **Type**: TypeScript
- **Size**: 16185 bytes
- **Lines**: 460

## Source Preview

```ts
import { MessageContextType, type AgentRuleMessageContext } from '@onlook/models';
import { describe, expect, test } from 'bun:test';
import { AgentRuleContext } from '../../src/contexts/classes/agent-rule';

describe('AgentRuleContext', () => {
    const createMockAgentRuleContext = (overrides: Partial<AgentRuleMessageContext> = {}): AgentRuleMessageContext => ({
        type: MessageContextType.AGENT_RULE,
        content: `## Project Guidelines

### Code Style
- Use TypeScript for all new code
- Follow ESLint rules strictly
- Use Prettier for formatting

### Architecture
- Follow MVC pattern
- Use dependency injection
- Keep components small and focused`,
        displayName: 'CLAUDE.md',
        path: '/project/CLAUDE.md',
        ...overrides,
    });

    describe('static properties', () => {
        test('should have correct context type', () => {
            expect(AgentRuleContext.contextType).toBe(MessageContextType.AGENT_RULE);
        });

        test('should have correct display name', () => {
            expect(AgentRuleContext.displayName).toBe('Agent Rule');
        });

        test('should have an icon', () => {
            expect(AgentRuleContext.icon).toBeDefined();
        });
    });

    describe('getPrompt', () => {
        test('should generate correct prompt format', () => {
            const context = createMockAgentRuleContext();
            const prompt = AgentRuleContext.getPrompt(context);

            expect(prompt).toContain('/project/CLAUDE.md');
            expect(prompt).toContain('## Project Guidelines');
            expect(prompt).toContain('### Code Style');
            expect(prompt).toContain('- Use TypeScript for all new code');
            expect(prompt).toContain('### Architecture');
        });

        test('should handle simple rule file', () => {
            const context = createMockAgentRuleContext({
                path: 'rules.txt',
                content: 'Always use semicolons in JavaScript',
            });
            const prompt = AgentRuleContext.getPrompt(context);

            expect(prompt).toBe('rules.txt\nAlways use semicolons in JavaScript');
        });

        test('should handle empty content', () => {
            const context = createMockAgentRuleContext({
                content: '',
            });
            const prompt = AgentRuleContext.getPrompt(context);

            expect(prompt).toContain('/project/CLAUDE.md');
            expect(prompt).toContain('\n');
        });

        test('should handle multiline markdown content', () => {
            const context = createMockAgentRuleContext({
                content: `# Agent Rules

## General Guidelines
1. Always validate inputs
2. Use proper error handling
3. Write comprehensive tests

## Specific Rules
- No console.log statements in production
- Use environment variables for configuration
- Follow the existing naming conventions

### Testing Requirements
- Unit tests for all functions
- Integration tests for API endpoints
- E2E tests for critical user flows`,
            });
            const prompt = AgentRuleContext.getPrompt(context);

            expect(prompt).toContain('# Agent Rules');
            expect(prompt).toContain('## General Guidelines');
            expect(prompt).toContain('1. Always validate inputs');
            expect(prompt).toContain('### Testing Requirements');
        });

        test('should handle path with special characters', () => {
            const context = createMockAgentRuleContext({
                path: '/project/rules & guidelines.md',
            });
```

## Overview

File located at `packages/ai/test/contexts/agent-rule-context.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
