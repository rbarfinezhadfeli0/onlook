# Documentation: font-extractors.test.ts

## File Metadata
- **Path**: `packages/fonts/test/font-extractors.test.ts`
- **Type**: TypeScript
- **Size**: 7046 bytes
- **Lines**: 225

## Source Preview

```ts
import { describe, test, expect, beforeEach, afterEach } from 'bun:test';
import {
    parseFontDeclarations,
    buildFontConfiguration,
    migrateFontsFromLayout,
} from '../src/helpers/font-extractors';
import { runDataDrivenTests } from './test-utils';
import { parse, traverse, T } from '@onlook/parser';
import path from 'path';

const __dirname = import.meta.dir;

describe('parseFontDeclarations', () => {
    const processParseFontDeclarations = (content: string): string => {
        const fonts = parseFontDeclarations(content);
        return JSON.stringify(fonts, null, 4);
    };

    runDataDrivenTests(
        {
            casesDir: path.resolve(__dirname, 'data/font-extractors/parse-font-declarations'),
            inputFileName: 'input',
            expectedFileName: 'expected',
        },
        processParseFontDeclarations,
    );

    test('should handle empty content', () => {
        const result = parseFontDeclarations('');
        expect(result).toEqual([]);
    });

    test('should handle content with no font imports', () => {
        const content = `
            import React from 'react';
            const Component = () => <div>Hello</div>;
        `;
        const result = parseFontDeclarations(content);
        expect(result).toEqual([]);
    });

    test('should handle invalid syntax gracefully', () => {
        const content = 'invalid javascript syntax {';
        expect(() => parseFontDeclarations(content)).toThrow();
    });
});

describe('buildFontConfiguration', () => {
    test('should build Google font configuration', () => {
        const content = `
            const config = {
                subsets: ['latin', 'latin-ext'],
                weight: ['400', '700'],
                style: ['normal', 'italic'],
                variable: '--font-inter',
                display: 'swap'
            };
        `;
        const ast = parse(content);
        let configArg: T.ObjectExpression | null = null;

        // Extract the object expression from the AST
        traverse(ast, {
            ObjectExpression(path) {
                configArg = path.node;
                path.stop();
            },
        });

        if (configArg) {
            const result = buildFontConfiguration('inter', 'Inter', configArg);
            expect(result).toEqual({
                id: 'inter',
                family: 'Inter',
                type: 'google',
                subsets: ['latin', 'latin-ext'],
                weight: ['400', '700'],
                styles: ['normal', 'italic'],
                variable: '--font-inter',
            });
        } else {
            throw new Error('Could not find object expression in test AST');
        }
    });

    test('should build local font configuration', () => {
        const content = `
            const config = {
                src: [
                    { path: './fonts/custom-regular.woff2', weight: '400', style: 'normal' },
                    { path: './fonts/custom-bold.woff2', weight: '700', style: 'normal' }
                ],
                variable: '--font-custom',
                display: 'swap'
            };
        `;
        const ast = parse(content);
        let configArg: T.ObjectExpression | null = null;

        // Extract the object expression from the AST
```

## Overview

File located at `packages/fonts/test/font-extractors.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
