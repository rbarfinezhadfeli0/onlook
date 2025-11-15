# Documentation: unified-cache.test.ts

## File Metadata
- **Path**: `apps/web/client/test/cache/unified-cache.test.ts`
- **Type**: TypeScript
- **Size**: 9383 bytes
- **Lines**: 262

## Source Preview

```ts
import { afterEach, beforeEach, describe, expect, mock, test } from 'bun:test';
import { UnifiedCacheManager } from '../../src/components/store/editor/cache/unified-cache';
import type { CacheConfig, Serializable } from '../../src/components/store/editor/cache/types';

// Mock localforage
mock.module('localforage', () => ({
    createInstance: mock(() => ({
        getItem: mock(async () => null),
        setItem: mock(async () => undefined),
        removeItem: mock(async () => undefined),
        clear: mock(async () => undefined),
    })),
}));

interface TestData extends Serializable {
    id: string;
    content: string;
    size?: number;
}

describe('UnifiedCacheManager', () => {
    let cacheManager: UnifiedCacheManager<TestData>;
    let config: CacheConfig;

    beforeEach(async () => {
        config = {
            name: 'test-cache',
            maxItems: 5,
            maxSizeBytes: 1024,
            ttlMs: 1000 * 60 * 5, // 5 minutes
            persistent: false, // Disable persistence for tests
        };
        
        cacheManager = new UnifiedCacheManager(config);
        await cacheManager.init();
    });

    afterEach(() => {
        cacheManager.clear();
    });

    test('should store and retrieve data', () => {
        const testData: TestData = { id: 'test1', content: 'Hello World' };
        
        cacheManager.set('key1', testData);
        const retrieved = cacheManager.get('key1');
        
        expect(retrieved).toEqual(testData);
    });

    test('should return undefined for non-existent keys', () => {
        const result = cacheManager.get('non-existent');
        expect(result).toBeUndefined();
    });

    test('should check if key exists', () => {
        const testData: TestData = { id: 'test1', content: 'Hello World' };
        
        expect(cacheManager.has('key1')).toBe(false);
        
        cacheManager.set('key1', testData);
        expect(cacheManager.has('key1')).toBe(true);
    });

    test('should delete items', () => {
        const testData: TestData = { id: 'test1', content: 'Hello World' };
        
        cacheManager.set('key1', testData);
        expect(cacheManager.has('key1')).toBe(true);
        
        const deleted = cacheManager.delete('key1');
        expect(deleted).toBe(true);
        expect(cacheManager.has('key1')).toBe(false);
    });

    test('should return false when deleting non-existent key', () => {
        const deleted = cacheManager.delete('non-existent');
        expect(deleted).toBe(false);
    });

    test('should clear all items', () => {
        cacheManager.set('key1', { id: '1', content: 'test1' });
        cacheManager.set('key2', { id: '2', content: 'test2' });
        
        expect(cacheManager.size).toBe(2);
        
        cacheManager.clear();
        expect(cacheManager.size).toBe(0);
    });

    test('should track cache size', () => {
        expect(cacheManager.size).toBe(0);
        
        cacheManager.set('key1', { id: '1', content: 'test1' });
        expect(cacheManager.size).toBe(1);
        
        cacheManager.set('key2', { id: '2', content: 'test2' });
        expect(cacheManager.size).toBe(2);
        
        cacheManager.delete('key1');
```

## Overview

File located at `apps/web/client/test/cache/unified-cache.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
