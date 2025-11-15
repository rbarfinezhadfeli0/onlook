# Documentation: helpers.test.ts

## File Metadata
- **Path**: `packages/ai/test/tools/helpers.test.ts`
- **Type**: TypeScript
- **Size**: 12987 bytes
- **Lines**: 309

## Source Preview

```ts
import { describe, expect, test } from 'bun:test';
import {
    DEFAULT_EXCLUDED_PATTERNS,
    FILE_TYPE_MAP,
    buildShellExclusionPattern,
    addFindExclusions,
    filterExcludedPaths,
    getFileTypePattern,
    escapeForShell,
    isPathExcluded
} from '@onlook/ai/src/tools/shared/helpers/cli';

describe('Tool Helpers', () => {
    describe('DEFAULT_EXCLUDED_PATTERNS', () => {
        test('should contain common directories and files to exclude', () => {
            expect(DEFAULT_EXCLUDED_PATTERNS).toContain('node_modules');
            expect(DEFAULT_EXCLUDED_PATTERNS).toContain('.git');
            expect(DEFAULT_EXCLUDED_PATTERNS).toContain('.next');
            expect(DEFAULT_EXCLUDED_PATTERNS).toContain('dist');
            expect(DEFAULT_EXCLUDED_PATTERNS).toContain('build');
            expect(DEFAULT_EXCLUDED_PATTERNS).toContain('*.log');
            expect(DEFAULT_EXCLUDED_PATTERNS).toContain('.DS_Store');
        });

        test('should be an array of strings', () => {
            expect(Array.isArray(DEFAULT_EXCLUDED_PATTERNS)).toBe(true);
            DEFAULT_EXCLUDED_PATTERNS.forEach(pattern => {
                expect(typeof pattern).toBe('string');
            });
        });
    });

    describe('FILE_TYPE_MAP', () => {
        test('should map common file types to extensions', () => {
            expect(FILE_TYPE_MAP.js).toBe('*.js');
            expect(FILE_TYPE_MAP.ts).toBe('*.ts');
            expect(FILE_TYPE_MAP.jsx).toBe('*.jsx');
            expect(FILE_TYPE_MAP.tsx).toBe('*.tsx');
            expect(FILE_TYPE_MAP.py).toBe('*.py');
            expect(FILE_TYPE_MAP.java).toBe('*.java');
        });

        test('should handle various programming languages', () => {
            expect(FILE_TYPE_MAP.rust).toBe('*.rs');
            expect(FILE_TYPE_MAP.go).toBe('*.go');
            expect(FILE_TYPE_MAP.cpp).toBe('*.cpp');
            expect(FILE_TYPE_MAP.html).toBe('*.html');
            expect(FILE_TYPE_MAP.css).toBe('*.css');
            expect(FILE_TYPE_MAP.json).toBe('*.json');
        });
    });

    describe('buildShellExclusionPattern', () => {
        test('should build exclusion pattern for default patterns', () => {
            const pattern = buildShellExclusionPattern();
            expect(pattern).toContain('[[ "$f" != */node_modules/* ]]');
            expect(pattern).toContain('[[ "$f" != */.git/* ]]');
            expect(pattern).toContain('[[ "$f" != *.log ]]');
            expect(pattern).toContain('&&');
        });

        test('should handle custom exclusion patterns', () => {
            const customPatterns = ['test', '*.tmp'];
            const pattern = buildShellExclusionPattern(customPatterns);
            expect(pattern).toContain('[[ "$f" != */test/* ]]');
            expect(pattern).toContain('[[ "$f" != *.tmp ]]');
        });

        test('should handle patterns with wildcards differently', () => {
            const patterns = ['test_dir', '*.log'];
            const pattern = buildShellExclusionPattern(patterns);
            
            // Wildcard pattern
            expect(pattern).toContain('[[ "$f" != *.log ]]');
            // Regular directory pattern
            expect(pattern).toContain('[[ "$f" != */test_dir/* ]]');
            expect(pattern).toContain('[[ "$(basename "$f")" != "test_dir" ]]');
        });

        test('should join conditions with &&', () => {
            const patterns = ['dir1', 'dir2'];
            const pattern = buildShellExclusionPattern(patterns);
            expect(pattern.includes('&&')).toBe(true);
        });

        test('should handle empty patterns array', () => {
            const pattern = buildShellExclusionPattern([]);
            expect(pattern).toBe('');
        });

        test('should handle single pattern', () => {
            const pattern = buildShellExclusionPattern(['test']);
            expect(pattern).toContain('[[ "$f" != */test/* ]]');
            expect(pattern).toContain('[[ "$(basename "$f")" != "test" ]]');
            expect(pattern).toContain('&&'); // Single non-wildcard patterns still use && for path and basename checks
        });
    });

    describe('addFindExclusions', () => {
        test('should add exclusions to find command', () => {
```

## Overview

File located at `packages/ai/test/tools/helpers.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
