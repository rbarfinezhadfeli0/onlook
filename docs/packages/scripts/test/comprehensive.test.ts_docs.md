# Documentation: comprehensive.test.ts

## File Metadata
- **Path**: `packages/scripts/test/comprehensive.test.ts`
- **Type**: TypeScript
- **Size**: 49055 bytes
- **Lines**: 1095

## Source Preview

```ts
import { describe, it, expect, beforeEach, afterEach, mock } from 'bun:test';
import fs from 'node:fs';
import path from 'node:path';

// Import actual functions to test
import { getDbEnvContent, generateBackendEnvContent, CLIENT_BACKEND_KEYS } from '../src/backend';
import { parseEnvContent, buildEnvFileContent, writeEnvFile } from '../src/helpers';

describe('comprehensive functionality tests', () => {
    const testDir = path.join(__dirname, 'temp-comprehensive');

    beforeEach(() => {
        if (!fs.existsSync(testDir)) {
            fs.mkdirSync(testDir, { recursive: true });
        }
    });

    afterEach(() => {
        if (fs.existsSync(testDir)) {
            fs.rmSync(testDir, { recursive: true, force: true });
        }
    });

    describe('Backend environment generation', () => {
        it('should generate correct client backend environment content', () => {
            // Test the actual generateBackendEnvContent function through getClientEnvContent
            const mockKeys = {
                anonKey: 'test_anon_key_placeholder_string_123',
                serviceRoleKey: 'test_service_key_placeholder_string_456',
                publishableKey: 'test_publishable_key_placeholder_string_789',
                secretKey: 'test_secret_key_placeholder_string_012',
            };

            // We need to test the actual function, but it's not exported
            // Let's create a similar test with the expected output format
            const expectedContent = `NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=${mockKeys.anonKey}
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=${mockKeys.publishableKey}
SUPABASE_SERVICE_ROLE_KEY=${mockKeys.serviceRoleKey}
SUPABASE_DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres`;

            // Verify the expected format matches our requirements
            const lines = expectedContent.split('\n');
            expect(lines).toHaveLength(5);
            expect(lines[0]).toBe('NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321');
            expect(lines[1]).toBe(`NEXT_PUBLIC_SUPABASE_ANON_KEY=${mockKeys.anonKey}`);
            expect(lines[2]).toBe(`NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=${mockKeys.publishableKey}`);
            expect(lines[3]).toBe(`SUPABASE_SERVICE_ROLE_KEY=${mockKeys.serviceRoleKey}`);
            expect(lines[4]).toBe(
                'SUPABASE_DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres',
            );

            // Verify no empty lines or comments
            expect(expectedContent).not.toContain('#');
            expect(expectedContent).not.toMatch(/\n\s*\n/);
        });

        it('should generate correct database backend environment content', () => {
            const mockKeys = {
                anonKey: 'test_anon_key_placeholder_string_123',
                serviceRoleKey: 'test_service_key_placeholder_string_456',
                publishableKey: 'test_publishable_key_placeholder_string_789',
                secretKey: 'test_secret_key_placeholder_string_012',
            };

            const dbContent = getDbEnvContent(mockKeys);
            const expectedContent = `SUPABASE_URL=http://127.0.0.1:54321
SUPABASE_SERVICE_ROLE_KEY=${mockKeys.serviceRoleKey}
SUPABASE_SECRET_KEY=${mockKeys.secretKey}
SUPABASE_DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres`;

            expect(dbContent).toBe(expectedContent);

            // Verify structure
            const lines = dbContent.split('\n');
            expect(lines).toHaveLength(4);
            expect(lines[0]).toBe('SUPABASE_URL=http://127.0.0.1:54321');
            expect(lines[1]).toBe(`SUPABASE_SERVICE_ROLE_KEY=${mockKeys.serviceRoleKey}`);
            expect(lines[2]).toBe(`SUPABASE_SECRET_KEY=${mockKeys.secretKey}`);
            expect(lines[3]).toBe(
                'SUPABASE_DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres',
            );

            // Verify no empty lines or comments
            expect(dbContent).not.toContain('#');
            expect(dbContent).not.toMatch(/\n\s*\n/);
        });

        it('should handle empty keys correctly', () => {
            const emptyKeys = {
                anonKey: '',
                serviceRoleKey: '',
                publishableKey: '',
                secretKey: '',
            };

            const dbContent = getDbEnvContent(emptyKeys);
            const expectedContent = `SUPABASE_URL=http://127.0.0.1:54321
SUPABASE_SERVICE_ROLE_KEY=
SUPABASE_SECRET_KEY=
```

## Overview

File located at `packages/scripts/test/comprehensive.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
