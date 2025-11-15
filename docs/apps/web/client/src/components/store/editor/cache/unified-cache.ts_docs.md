# Documentation: unified-cache.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/cache/unified-cache.ts`
- **Type**: TypeScript
- **Size**: 6480 bytes
- **Lines**: 199

## Source Preview

```ts
'use client';

import { jsonClone } from '@onlook/utility';
import localforage from 'localforage';
import { LRUCache } from 'lru-cache';
import type { CacheConfig, CachedItem, PersistentCacheData, Serializable } from './types';

export class UnifiedCacheManager<T extends Serializable = Serializable> {
    private memoryCache: LRUCache<string, CachedItem<T>>;
    private persistentStore?: LocalForage;
    private config: CacheConfig;
    private initialized = false;

    constructor(config: CacheConfig) {
        this.config = config;

        this.memoryCache = new LRUCache({
            max: config.maxItems,
            maxSize: config.maxSizeBytes,
            sizeCalculation: (item: CachedItem<T>) => item.size,
            ttl: config.ttlMs,
        });

        if (config.persistent && typeof window !== 'undefined') {
            this.persistentStore = localforage.createInstance({
                name: `onlook-cache-${config.name}`,
                storeName: 'cache',
                description: `Unified cache for ${config.name}`,
            });
        }
    }

    async init(): Promise<void> {
        if (this.initialized) return;

        if (this.persistentStore && this.memoryCache.size === 0) {
            await this.loadFromPersistent();
        }

        this.initialized = true;
    }

    get(key: string): T | undefined {
        const cached = this.memoryCache.get(key);
        return cached?.data;
    }

    set(key: string, data: T, contentHash?: string): void {
        const size = this.estimateSize(data);
        const item: CachedItem<T> = {
            data,
            timestamp: Date.now(),
            contentHash,
            size,
        };

        this.memoryCache.set(key, item);

        // Trigger periodic persistence
        if (this.shouldPersist()) {
            this.saveToPersistent().catch(console.warn);
        }
    }

    has(key: string): boolean {
        return this.memoryCache.has(key);
    }

    delete(key: string): boolean {
        return this.memoryCache.delete(key);
    }

    clear(): void {
        this.memoryCache.clear();
    }

    get size(): number {
        return this.memoryCache.size;
    }

    entries(): IterableIterator<[string, T]> {
        const entries: [string, T][] = [];
        for (const [key, cached] of this.memoryCache.entries()) {
            entries.push([key, cached.data]);
        }
        return entries[Symbol.iterator]();
    }

    keys(): IterableIterator<string> {
        return this.memoryCache.keys();
    }

    // Content-based cache checking
    getCached(key: string, currentContentHash?: string): T | undefined {
        const cached = this.memoryCache.get(key);
        if (!cached) return undefined;

        if (currentContentHash && cached.contentHash !== currentContentHash) {
            this.delete(key);
            return undefined;
```

## Overview

File located at `apps/web/client/src/components/store/editor/cache/unified-cache.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
