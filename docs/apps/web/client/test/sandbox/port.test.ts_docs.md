# Documentation: port.test.ts

## File Metadata
- **Path**: `apps/web/client/test/sandbox/port.test.ts`
- **Type**: TypeScript
- **Size**: 6553 bytes
- **Lines**: 162

## Source Preview

```ts
import { describe, expect, it, beforeEach, afterEach } from 'bun:test';
import { detectPortFromPackageJson } from '../../src/app/projects/import/local/_context/index';
import { ProcessedFileType, type ProcessedFile } from '../../src/app/projects/types';

describe('detectPortFromPackageJson', () => {
    let originalConsoleError: typeof console.error;

    beforeEach(() => {
        originalConsoleError = console.error;
        // Suppress all console errors for this test suite since they test error conditions
        console.error = () => {};
    });

    afterEach(() => {
        console.error = originalConsoleError;
    });

    const createMockFile = (content: string): ProcessedFile => ({
        path: 'package.json',
        content,
        type: ProcessedFileType.TEXT,
    });

    it('returns default port (3000) when packageJsonFile is undefined', () => {
        const result = detectPortFromPackageJson(undefined);
        expect(result).toBe(3000);
    });

    it('returns default port when file content is not a string', () => {
        const mockFile: ProcessedFile = {
            path: 'package.json',
            content: new ArrayBuffer(8),
            type: ProcessedFileType.BINARY,
        };
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(3000);
    });

    it('returns default port when file type is not TEXT', () => {
        const mockFile: ProcessedFile = {
            path: 'package.json',
            content: new ArrayBuffer(8),
            type: ProcessedFileType.BINARY,
        };
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(3000);
    });

    it('returns default port when JSON is invalid', () => {
        const mockFile = createMockFile('invalid json {');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(3000);
    });

    it('returns default port when scripts section is missing', () => {
        const mockFile = createMockFile('{"name": "test-project"}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(3000);
    });

    it('returns default port when dev script is missing', () => {
        const mockFile = createMockFile('{"scripts": {"build": "next build"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(3000);
    });

    it('returns default port when dev script is not a string', () => {
        const mockFile = createMockFile('{"scripts": {"dev": null}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(3000);
    });

    it('detects port from PORT= environment variable format', () => {
        const mockFile = createMockFile('{"scripts": {"dev": "PORT=4000 next dev"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(4000);
    });

    it('detects port from --port= flag format', () => {
        const mockFile = createMockFile('{"scripts": {"dev": "next dev --port=5000"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(5000);
    });

    it('detects port from --port flag with space format', () => {
        const mockFile = createMockFile('{"scripts": {"dev": "next dev --port 6000"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(6000);
    });

    it('detects port from -p flag format', () => {
        const mockFile = createMockFile('{"scripts": {"dev": "next dev -p 7000"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(7000);
    });

    it('detects port from -p flag with multiple spaces', () => {
        const mockFile = createMockFile('{"scripts": {"dev": "next dev -p  8000"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(8000);
```

## Overview

File located at `apps/web/client/test/sandbox/port.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
