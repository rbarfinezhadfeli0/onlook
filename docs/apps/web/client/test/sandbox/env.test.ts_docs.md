# Documentation: env.test.ts

## File Metadata
- **Path**: `apps/web/client/test/sandbox/env.test.ts`
- **Type**: TypeScript
- **Size**: 7338 bytes
- **Lines**: 277

## Source Preview

```ts
import { describe, expect, test } from 'bun:test';
import { parseEnvContent } from '../../src/server/api/routers/publish/helpers/env';

describe('parseEnvContent', () => {
    test('should parse basic key-value pairs', () => {
        const content = `
API_KEY=abc123
DATABASE_URL=postgres://localhost:5432/db
PORT=3000
        `.trim();

        const result = parseEnvContent(content);

        expect(result).toEqual({
            API_KEY: 'abc123',
            DATABASE_URL: 'postgres://localhost:5432/db',
            PORT: '3000'
        });
    });

    test('should ignore comment lines', () => {
        const content = `
# This is a comment
API_KEY=abc123
# Another comment
DATABASE_URL=postgres://localhost:5432/db
        `.trim();

        const result = parseEnvContent(content);

        expect(result).toEqual({
            API_KEY: 'abc123',
            DATABASE_URL: 'postgres://localhost:5432/db'
        });
    });

    test('should ignore empty lines', () => {
        const content = `API_KEY=abc123

DATABASE_URL=postgres://localhost:5432/db

PORT=3000`;

        const result = parseEnvContent(content);

        expect(result).toEqual({
            API_KEY: 'abc123',
            DATABASE_URL: 'postgres://localhost:5432/db',
            PORT: '3000'
        });
    });

    test('should handle double-quoted values', () => {
        const content = `
API_KEY="abc123"
MESSAGE="Hello, World!"
COMPLEX_VALUE="value with spaces and symbols!@#"
        `.trim();

        const result = parseEnvContent(content);

        expect(result).toEqual({
            API_KEY: 'abc123',
            MESSAGE: 'Hello, World!',
            COMPLEX_VALUE: 'value with spaces and symbols!@#'
        });
    });

    test('should handle single-quoted values', () => {
        const content = `
API_KEY='abc123'
MESSAGE='Hello, World!'
COMPLEX_VALUE='value with spaces and symbols!@#'
        `.trim();

        const result = parseEnvContent(content);

        expect(result).toEqual({
            API_KEY: 'abc123',
            MESSAGE: 'Hello, World!',
            COMPLEX_VALUE: 'value with spaces and symbols!@#'
        });
    });

    test('should handle mixed quote types', () => {
        const content = `
API_KEY="abc123"
MESSAGE='Hello, World!'
UNQUOTED_VALUE=simple
        `.trim();

        const result = parseEnvContent(content);

        expect(result).toEqual({
            API_KEY: 'abc123',
            MESSAGE: 'Hello, World!',
            UNQUOTED_VALUE: 'simple'
        });
    });
```

## Overview

File located at `apps/web/client/test/sandbox/env.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
