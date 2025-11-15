# Documentation: ids.test.ts

## File Metadata
- **Path**: `packages/parser/test/ids.test.ts`
- **Type**: TypeScript
- **Size**: 54143 bytes
- **Lines**: 1166

## Source Preview

```ts
import { describe, expect, test } from 'bun:test';
import fs from 'fs';
import path from 'path';
import { addOidsToAst, getAstFromContent, getContentFromAst } from 'src';

const __dirname = import.meta.dir;

const OBFUSCATED_ID = 'REPLACED_OIDS';

const sanitizeOids = (content: string) => {
    return content.replace(/data-oid="[^"]*"/g, `data-oid="${OBFUSCATED_ID}"`);
};

describe('addOidsToAst', () => {
    const SHOULD_UPDATE_EXPECTED = false;
    const casesDir = path.resolve(__dirname, 'data/ids');

    const testCases = fs.readdirSync(casesDir);

    for (const testCase of testCases) {
        test(`should handle case: ${testCase}`, async () => {
            const caseDir = path.resolve(casesDir, testCase);
            const files = fs.readdirSync(caseDir);

            const inputFile = files.find((f) => f.startsWith('input.'));
            const expectedFile = files.find((f) => f.startsWith('expected.'));

            if (!inputFile || !expectedFile) {
                throw new Error(`Test case ${testCase} is missing input or expected file.`);
            }

            const inputPath = path.resolve(caseDir, inputFile);
            const expectedPath = path.resolve(caseDir, expectedFile);

            const inputContent = await Bun.file(inputPath).text();
            const ast = getAstFromContent(inputContent);
            if (!ast) throw new Error('Failed to parse input code');

            const { ast: astWithIds } = addOidsToAst(ast);
            const result = await getContentFromAst(astWithIds, inputContent);

            if (SHOULD_UPDATE_EXPECTED) {
                await Bun.write(expectedPath, result);
            }

            const expectedContent = await Bun.file(expectedPath).text();

            const sanitizedResult = sanitizeOids(result);
            const sanitizedExpected = sanitizeOids(expectedContent);

            expect(sanitizedResult).toBe(sanitizedExpected);
        });
    }

    describe('branch-aware OID handling', () => {
        test('should preserve existing OIDs from same branch', async () => {
            const inputContent = `<div data-oid="existing-oid">Content</div>`;
            const ast = getAstFromContent(inputContent);
            if (!ast) throw new Error('Failed to parse input code');

            const globalOids = new Set(['existing-oid']);
            const branchOidMap = new Map([['existing-oid', 'branch-1']]);

            const { ast: astWithIds, modified } = addOidsToAst(
                ast,
                globalOids,
                branchOidMap,
                'branch-1',
            );

            const result = await getContentFromAst(astWithIds, inputContent);

            expect(modified).toBe(false); // Should not modify same-branch OIDs
            expect(result).toContain('data-oid="existing-oid"'); // Should preserve original OID
        });

        test('should replace OIDs that conflict with different branches', async () => {
            const inputContent = `<div data-oid="conflicting-oid">Content</div>`;
            const ast = getAstFromContent(inputContent);
            if (!ast) throw new Error('Failed to parse input code');

            const globalOids = new Set(['conflicting-oid']);
            const branchOidMap = new Map([['conflicting-oid', 'other-branch']]);

            const { ast: astWithIds, modified } = addOidsToAst(
                ast,
                globalOids,
                branchOidMap,
                'current-branch',
            );

            const result = await getContentFromAst(astWithIds, inputContent);

            expect(modified).toBe(true); // Should modify conflicting OIDs
            expect(result).not.toContain('data-oid="conflicting-oid"'); // Should replace with new OID
            expect(result).toMatch(/data-oid="[a-z0-9\-\._:]{7}"/); // Should have new OID with expected format
        });

        test('should add OIDs to elements without them and ensure uniqueness', async () => {
            const inputContent = `<div>Content without OID</div>`;
```

## Overview

File located at `packages/parser/test/ids.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
