# port.test.ts

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/test/sandbox/port.test.ts`
- **Extension**: .ts
- **Size**: 6,553 characters, 637 words, 163 lines
- **Language**: typescript

## Original Source

```typescript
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
    });

    it('returns default port for invalid port number (negative)', () => {
        const mockFile = createMockFile('{"scripts": {"dev": "next dev --port -1"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(3000);
    });

    it('returns default port for invalid port number (too large)', () => {
        const mockFile = createMockFile('{"scripts": {"dev": "next dev --port 99999"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(3000);
    });

    it('returns default port for invalid port number (zero)', () => {
        const mockFile = createMockFile('{"scripts": {"dev": "next dev --port 0"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(3000);
    });

    it('returns default port when no port is specified in dev script', () => {
        const mockFile = createMockFile('{"scripts": {"dev": "next dev"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(3000);
    });

    it('detects valid port at maximum range (65535)', () => {
        const mockFile = createMockFile('{"scripts": {"dev": "next dev --port 65535"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(65535);
    });

    it('detects valid port at minimum range (1)', () => {
        const mockFile = createMockFile('{"scripts": {"dev": "next dev --port 1"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(1);
    });

    it('handles complex dev script with multiple options', () => {
        const mockFile = createMockFile('{"scripts": {"dev": "cross-env NODE_ENV=development next dev --port 4500 --turbo"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(4500);
    });

    it('uses first port match when multiple port specifications exist', () => {
        const mockFile = createMockFile('{"scripts": {"dev": "PORT=3500 next dev --port 4500"}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(3500);
    });

    it('handles scripts object that is not an object', () => {
        const mockFile = createMockFile('{"scripts": "not an object"}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(3000);
    });

    it('handles malformed JSON that parses but has unexpected structure', () => {
        const mockFile = createMockFile('{"scripts": {"dev": {"nested": "object"}}}');
        const result = detectPortFromPackageJson(mockFile);
        expect(result).toBe(3000);
    });
});

```

## High-Level Overview

This file is located at `apps/web/client/test/sandbox/port.test.ts` in the repository structure.

This appears to be a test file.

## Detailed Walkthrough

### Dependencies/Imports

- `bun:test`
- `../../src/app/projects/import/local/_context/index`
- `../../src/app/projects/types`

## Usage Examples

See the source code above for implementation details.

## Performance & Security Notes

- Review this file for any security-sensitive operations
- Check for proper input validation and error handling
- Ensure no hardcoded credentials or secrets

## Related Files

This file may interact with other files in the repository. See folder documentation for context.

## Tests

Check for corresponding test files in test directories.

---
*Documentation generated by Repo Book Generator v1.0.0*
