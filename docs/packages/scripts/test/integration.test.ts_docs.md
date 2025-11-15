# Documentation: integration.test.ts

## File Metadata
- **Path**: `packages/scripts/test/integration.test.ts`
- **Type**: TypeScript
- **Size**: 7485 bytes
- **Lines**: 203

## Source Preview

```ts
import { describe, it, expect, beforeEach, afterEach } from 'bun:test';
import fs from 'node:fs';
import path from 'node:path';

describe('environment file integration tests', () => {
    const testDir = path.join(__dirname, 'temp-integration');
    const testEnvPath = path.join(testDir, '.env');

    beforeEach(() => {
        // Create test directory
        if (!fs.existsSync(testDir)) {
            fs.mkdirSync(testDir, { recursive: true });
        }
    });

    afterEach(() => {
        // Clean up test files
        if (fs.existsSync(testDir)) {
            fs.rmSync(testDir, { recursive: true, force: true });
        }
    });

    it('should handle reading existing environment files', () => {
        // Create a test .env file
        const existingContent = `# Database config
DB_HOST=localhost
DB_PORT=5432

# API Keys
API_KEY=test_api_key_placeholder_safe_123
OPTIONAL_KEY=

# URLs with special characters
WEBHOOK_URL=https://example.com/webhook?token=test_token_placeholder&user=test
`;

        fs.writeFileSync(testEnvPath, existingContent);

        // Read and parse the file (simulating what our code does)
        const content = fs.readFileSync(testEnvPath, 'utf-8');
        const lines = content.split('\n');

        const envVars: Record<string, string> = {};
        let currentComment = '';

        for (const line of lines) {
            const trimmedLine = line.trim();

            if (trimmedLine.startsWith('#')) {
                currentComment = trimmedLine;
            } else if (trimmedLine.includes('=')) {
                const [key, ...valueParts] = trimmedLine.split('=');
                if (key) {
                    envVars[key] = valueParts.join('=');
                }
                currentComment = '';
            }
        }

        expect(envVars.DB_HOST).toBe('localhost');
        expect(envVars.DB_PORT).toBe('5432');
        expect(envVars.API_KEY).toBe('test_api_key_placeholder_safe_123');
        expect(envVars.OPTIONAL_KEY).toBe('');
        expect(envVars.WEBHOOK_URL).toBe(
            'https://example.com/webhook?token=test_token_placeholder&user=test',
        );
    });

    it('should handle merging new and existing environment variables', () => {
        // Create existing .env file
        const existingContent = `EXISTING_KEY=existing_value
CONFLICT_KEY=old_value
`;
        fs.writeFileSync(testEnvPath, existingContent);

        // Simulate new content to merge
        const newContent = `CONFLICT_KEY=new_value
NEW_KEY=new_value
`;

        // Read existing
        const existing = fs.readFileSync(testEnvPath, 'utf-8');
        const existingVars: Record<string, string> = {};

        existing.split('\n').forEach((line) => {
            if (line.includes('=') && !line.startsWith('#')) {
                const [key, ...valueParts] = line.split('=');
                if (key) existingVars[key] = valueParts.join('=');
            }
        });

        // Parse new content
        const newVars: Record<string, string> = {};
        newContent.split('\n').forEach((line) => {
            if (line.includes('=') && !line.startsWith('#')) {
                const [key, ...valueParts] = line.split('=');
                if (key) newVars[key] = valueParts.join('=');
            }
        });
```

## Overview

File located at `packages/scripts/test/integration.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
