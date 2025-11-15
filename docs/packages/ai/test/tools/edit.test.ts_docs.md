# Documentation: edit.test.ts

## File Metadata
- **Path**: `packages/ai/test/tools/edit.test.ts`
- **Type**: TypeScript
- **Size**: 6823 bytes
- **Lines**: 184

## Source Preview

```ts
import { SearchReplaceEditTool } from '@onlook/ai/src/tools/classes/search-replace-edit';
import { SearchReplaceMultiEditFileTool } from '@onlook/ai/src/tools/classes/search-replace-multi-edit';
import type { EditorEngine } from '@onlook/web-client/src/components/store/editor/engine';
import { describe, expect, test, mock } from 'bun:test';

describe('SearchReplaceEditTool', () => {
    test('should replace single occurrence', async () => {
        let writtenContent = '';
        const mockFileSystem = {
            initialize: mock(() => Promise.resolve()),
            readFile: mock(() => Promise.resolve('Hello world, this is a test')),
            writeFile: mock((path: string, content: string) => {
                writtenContent = content;
                return Promise.resolve(true);
            })
        };

        const mockEditorEngine = {
            branches: {
                getBranchDataById: mock(() => ({ codeEditor: mockFileSystem }))
            }
        } as unknown as EditorEngine;

        const tool = new SearchReplaceEditTool();
        const result = await tool.handle({
            branchId: 'test-branch',
            file_path: '/test/file.ts',
            old_string: 'Hello',
            new_string: 'Hi',
            replace_all: false,
        }, mockEditorEngine);

        expect(result).toBe('File /test/file.ts edited successfully');
        expect(writtenContent).toBe('Hi world, this is a test');
    });

    test('should throw error when string not found', async () => {
        const mockFileSystem = {
            initialize: mock(() => Promise.resolve()),
            readFile: mock(() => Promise.resolve('Hello world')),
            writeFile: mock(() => Promise.resolve(true))
        };

        const mockEditorEngine = {
            branches: {
                getBranchDataById: mock(() => ({ codeEditor: mockFileSystem }))
            }
        } as unknown as EditorEngine;

        const tool = new SearchReplaceEditTool();
        
        await expect(tool.handle({
            branchId: 'test-branch',
            file_path: '/test/file.ts',
            old_string: 'NotFound',
            new_string: 'Replacement',
            replace_all: false,
        }, mockEditorEngine)).rejects.toThrow('String not found in file: NotFound');
    });

    test('should replace all occurrences when replace_all is true', async () => {
        let writtenContent = '';
        const mockFileSystem = {
            initialize: mock(() => Promise.resolve()),
            readFile: mock(() => Promise.resolve('test test test')),
            writeFile: mock((path: string, content: string) => {
                writtenContent = content;
                return Promise.resolve(true);
            })
        };

        const mockEditorEngine = {
            branches: {
                getBranchDataById: mock(() => ({ codeEditor: mockFileSystem }))
            }
        } as unknown as EditorEngine;

        const tool = new SearchReplaceEditTool();
        const result = await tool.handle({
            branchId: 'test-branch',
            file_path: '/test/file.ts',
            old_string: 'test',
            new_string: 'replacement',
            replace_all: true,
        }, mockEditorEngine);

        expect(result).toBe('File /test/file.ts edited successfully');
        expect(writtenContent).toBe('replacement replacement replacement');
    });

    test('should handle missing file system', async () => {
        const mockEditorEngine = {
            branches: {
                getBranchDataById: mock(() => null)
            }
        } as unknown as EditorEngine;

        const tool = new SearchReplaceEditTool();
        
        await expect(tool.handle({
```

## Overview

File located at `packages/ai/test/tools/edit.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
