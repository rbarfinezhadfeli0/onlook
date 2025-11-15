# Documentation: next-config.test.ts

## File Metadata
- **Path**: `packages/parser/test/next-config.test.ts`
- **Type**: TypeScript
- **Size**: 6495 bytes
- **Lines**: 161

## Source Preview

```ts
import { JS_FILE_EXTENSIONS } from '@onlook/constants';
import { type FileOperations } from '@onlook/utility';
import { describe, expect, test } from 'bun:test';
import fs from 'fs';
import path from 'path';
import { getAstFromContent, getContentFromAst } from '../src';
import { addNextBuildConfig } from '../src/code-edit/next-config';

const __dirname = import.meta.dir;

describe('Build Config Tests', () => {
    // Mock FileOperations for testing
    const createMockFileOps = (configFiles: Record<string, string>): FileOperations => {
        let files = { ...configFiles };

        return {
            readFile: async (filePath: string) => {
                return files[filePath] || null;
            },
            writeFile: async (filePath: string, content: string) => {
                files[filePath] = content;
                return true;
            },
            fileExists: async (filePath: string) => {
                return filePath in files;
            },
            delete: async (filePath: string) => {
                delete files[filePath];
                return true;
            },
            copy: async () => true,
        };
    };

    describe('addNextBuildConfig', () => {
        const SHOULD_UPDATE_EXPECTED = false;
        const casesDir = path.resolve(__dirname, 'data/next-config');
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

                const extension = path.extname(inputFile);
                const configFilename = `next.config${extension}`;

                const configContent = await Bun.file(inputPath).text();
                const fileOps = createMockFileOps({ [configFilename]: configContent });

                const result = await addNextBuildConfig(fileOps);
                expect(result).toBe(true);

                const modifiedContent = await fileOps.readFile(configFilename);

                if (SHOULD_UPDATE_EXPECTED) {
                    await Bun.write(expectedPath, modifiedContent as string);
                }

                const expectedContent = await Bun.file(expectedPath).text();
                expect(modifiedContent).toBe(expectedContent);
            });
        }

        test('should return false when no config file exists', async () => {
            const fileOps = createMockFileOps({});
            const result = await addNextBuildConfig(fileOps);
            expect(result).toBe(false);
        });

        test('should return false when config file is empty', async () => {
            const fileOps = createMockFileOps({
                'next.config.js': '',
            });

            const result = await addNextBuildConfig(fileOps);
            expect(result).toBe(false);
        });

        test('should return false when readFile returns null', async () => {
            const fileOps: FileOperations = {
                readFile: async () => null,
                writeFile: async () => true,
                fileExists: async () => true,
                delete: async () => true,
                copy: async () => true,
            };

            const result = await addNextBuildConfig(fileOps);
            expect(result).toBe(false);
```

## Overview

File located at `packages/parser/test/next-config.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
