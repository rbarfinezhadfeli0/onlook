# Documentation: name.test.ts

## File Metadata
- **Path**: `packages/utility/test/name.test.ts`
- **Type**: TypeScript
- **Size**: 13975 bytes
- **Lines**: 383

## Source Preview

```ts
import { describe, expect, it } from 'bun:test';
import { generateUniqueBranchName } from '../src/name';

describe('generateUniqueBranchName', () => {
    it('should return the base name if it does not exist', () => {
        const result = generateUniqueBranchName('main', ['feature-branch', 'develop']);
        expect(result).toBe('main');
    });

    it('should return main (1) when main exists', () => {
        const result = generateUniqueBranchName('main', ['main', 'feature-branch']);
        expect(result).toBe('main (1)');
    });

    it('should return main (2) when main and main (1) exist', () => {
        const result = generateUniqueBranchName('main', ['main', 'main (1)', 'feature-branch']);
        expect(result).toBe('main (2)');
    });

    it('should return main (3) when main, main (1), and main (2) exist', () => {
        const result = generateUniqueBranchName('main', [
            'main',
            'main (1)',
            'main (2)',
            'feature-branch',
        ]);
        expect(result).toBe('main (3)');
    });

    it('should handle gaps in numbering correctly', () => {
        // If main (1) is deleted, next should be main (2), not main (1)
        const result = generateUniqueBranchName('main', ['main', 'main (2)', 'main (3)']);
        expect(result).toBe('main (1)');
    });

    it('should handle non-sequential numbers', () => {
        const result = generateUniqueBranchName('main', [
            'main',
            'main (1)',
            'main (5)',
            'main (10)',
        ]);
        expect(result).toBe('main (2)');
    });

    it('should work with branch names containing special characters', () => {
        const result = generateUniqueBranchName('feature-ui-2.0', [
            'feature-ui-2.0',
            'other-branch',
        ]);
        expect(result).toBe('feature-ui-2.0 (1)');
    });

    it('should work with branch names containing parentheses', () => {
        const baseName = 'fix (urgent)';
        const result = generateUniqueBranchName(baseName, [baseName, 'other-branch']);
        expect(result).toBe('fix (urgent) (1)');
    });

    it('should work with branch names containing numbers', () => {
        const result = generateUniqueBranchName('v2.0', ['v2.0', 'v2.0 (1)', 'other-branch']);
        expect(result).toBe('v2.0 (2)');
    });

    it('should handle empty existing names array', () => {
        const result = generateUniqueBranchName('main', []);
        expect(result).toBe('main');
    });

    it('should handle very long branch names', () => {
        const longName = 'this-is-a-very-long-branch-name-with-many-characters-and-dashes';
        const result = generateUniqueBranchName(longName, [longName]);
        expect(result).toBe(`${longName} (1)`);
    });

    it('should find the next available number in a complex scenario', () => {
        // Scenario: main, main (1), main (3), main (5) exist
        // Should return main (2)
        const result = generateUniqueBranchName('main', [
            'main',
            'main (1)',
            'main (3)',
            'main (5)',
            'other-branch',
            'feature-x',
        ]);
        expect(result).toBe('main (2)');
    });

    it('should ignore similarly named branches that do not match the pattern exactly', () => {
        // These should be ignored: 'main (1) copy', 'main-(1)', 'main (1)-branch'
        const result = generateUniqueBranchName('main', [
            'main',
            'main (1) copy',
            'main-(1)',
            'main (1)-branch',
            'main-1',
        ]);
        expect(result).toBe('main (1)');
    });
```

## Overview

File located at `packages/utility/test/name.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
