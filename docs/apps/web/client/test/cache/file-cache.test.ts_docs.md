# Documentation: file-cache.test.ts

## File Metadata
- **Path**: `apps/web/client/test/cache/file-cache.test.ts`
- **Type**: TypeScript
- **Size**: 17510 bytes
- **Lines**: 494

## Source Preview

```ts
import type { SandboxDirectory, SandboxFile } from '@onlook/models';
import { afterEach, beforeEach, describe, expect, mock, test } from 'bun:test';
import { FileCacheManager } from '../../src/components/store/editor/cache/file-cache';

// Mock localforage
mock.module('localforage', () => ({
    createInstance: mock(() => ({
        getItem: mock(async () => null),
        setItem: mock(async () => undefined),
        removeItem: mock(async () => undefined),
        clear: mock(async () => undefined),
    })),
}));

describe('FileCacheManager', () => {
    let fileCacheManager: FileCacheManager;
    let mockReadFile: any;
    let mockWriteFile: any;

    beforeEach(async () => {
        fileCacheManager = new FileCacheManager();
        await fileCacheManager.init();

        mockReadFile = mock(async (path: string): Promise<SandboxFile | null> => {
            if (path === 'test.tsx') {
                return {
                    type: 'text',
                    path: 'test.tsx',
                    content: '<div>Test Component</div>'
                };
            } else if (path === 'image.png') {
                return {
                    type: 'binary',
                    path: 'image.png',
                    content: new Uint8Array([1, 2, 3, 4])
                };
            }
            return null;
        });

        mockWriteFile = mock(async (path: string, content: string | Uint8Array) => {
            return true;
        });
    });

    afterEach(async () => {
        await fileCacheManager.clear();
    });

    test('should store and retrieve text files', () => {
        const textFile: SandboxFile = {
            type: 'text',
            path: 'test.tsx',
            content: '<div>Hello World</div>'
        };

        fileCacheManager.setFile(textFile);
        const retrieved = fileCacheManager.getFile('test.tsx');

        expect(retrieved).toEqual(textFile);
    });

    test('should store and retrieve binary files', () => {
        const binaryFile: SandboxFile = {
            type: 'binary',
            path: 'image.png',
            content: new Uint8Array([1, 2, 3, 4])
        };

        fileCacheManager.setFile(binaryFile);
        const retrieved = fileCacheManager.getFile('image.png');

        expect(retrieved).toEqual(binaryFile);
    });

    test('should handle files with null content', () => {
        const emptyFile: SandboxFile = {
            type: 'text',
            path: 'empty.tsx',
            content: null
        };

        fileCacheManager.setFile(emptyFile);
        const retrieved = fileCacheManager.getFile('empty.tsx');

        expect(retrieved).toEqual(emptyFile);
    });

    test('should check if file exists', () => {
        const testFile: SandboxFile = {
            type: 'text',
            path: 'test.tsx',
            content: 'content'
        };

        expect(fileCacheManager.hasFile('test.tsx')).toBe(false);

        fileCacheManager.setFile(testFile);
        expect(fileCacheManager.hasFile('test.tsx')).toBe(true);
    });
```

## Overview

File located at `apps/web/client/test/cache/file-cache.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
