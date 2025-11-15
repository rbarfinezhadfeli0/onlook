# Documentation: preload.test.ts

## File Metadata
- **Path**: `packages/parser/test/preload.test.ts`
- **Type**: TypeScript
- **Size**: 11528 bytes
- **Lines**: 331

## Source Preview

```ts
import * as t from '@babel/types';
import { DEPRECATED_PRELOAD_SCRIPT_SRCS, ONLOOK_PRELOAD_SCRIPT_SRC } from '@onlook/constants';
import { describe, expect, test } from 'bun:test';
import fs from 'fs';
import path from 'path';
import {
    getAstFromContent,
    getContentFromAst,
    removeDeprecatedPreloadScripts,
    scanForPreloadScript,
} from 'src';

const __dirname = import.meta.dir;

describe('Environment-dependent behavior', () => {
    test('should remove correct deprecated scripts for current environment', async () => {
        const input = `import Script from 'next/script';
export default function Document() {
    return (
        <html>
            <head>
                <Script type="module" src="${ONLOOK_PRELOAD_SCRIPT_SRC}" />
                <Script type="module" src="${DEPRECATED_PRELOAD_SCRIPT_SRCS[0]}" />
            </head>
            <body>
                <main />
            </body>
        </html>
    );
}`;

        const ast = getAstFromContent(input);
        if (!ast) throw new Error('Failed to parse input code');

        removeDeprecatedPreloadScripts(ast);
        const result = await getContentFromAst(ast, input);

        // Current environment script should remain
        expect(result).toContain(`src="${ONLOOK_PRELOAD_SCRIPT_SRC}"`);
        // Deprecated script for current environment should be removed
        expect(result).not.toContain(`src="${DEPRECATED_PRELOAD_SCRIPT_SRCS[0]}"`);
        // Other deprecated scripts should also be removed
        expect(result).not.toContain(`src="${DEPRECATED_PRELOAD_SCRIPT_SRCS[0]}"`);
    });

    test('should scan correctly for production environment script', async () => {
        const input = `import Script from 'next/script';
export default function Document() {
    return (
        <html>
            <body>
                <Script type="module" src="${ONLOOK_PRELOAD_SCRIPT_SRC}" />
            </body>
        </html>
    );
}`;

        const ast = getAstFromContent(input);
        if (!ast) throw new Error('Failed to parse input code');

        const result = scanForPreloadScript(ast);

        expect(result.scriptCount).toBe(1);
        expect(result.deprecatedScriptCount).toBe(0);
        expect(result.injectedCorrectly).toBe(true);
    });

    test('should identify deprecated script as deprecated for production environment', async () => {
        const input = `import Script from 'next/script';
export default function Document() {
    return (
        <html>
            <body>
                <Script type="module" src="${ONLOOK_PRELOAD_SCRIPT_SRC}" />
                <Script type="module" src="${DEPRECATED_PRELOAD_SCRIPT_SRCS[0]}" />
            </body>
        </html>
    );
}`;

        const ast = getAstFromContent(input);
        if (!ast) throw new Error('Failed to parse input code');

        const result = scanForPreloadScript(ast);

        expect(result.scriptCount).toBe(1);
        expect(result.deprecatedScriptCount).toBe(1);
        expect(result.injectedCorrectly).toBe(true);
    });

    test('should handle mixed current and deprecated scripts for development environment', async () => {
        process.env.NODE_ENV = 'development';
        const input = `import Script from 'next/script';
export default function Document() {
    return (
        <html>
            <body>
                <Script type="module" src="${ONLOOK_PRELOAD_SCRIPT_SRC}" />
            </body>
        </html>
```

## Overview

File located at `packages/parser/test/preload.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
