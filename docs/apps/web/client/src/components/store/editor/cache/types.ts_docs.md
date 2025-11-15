# Documentation: types.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/cache/types.ts`
- **Type**: TypeScript
- **Size**: 769 bytes
- **Lines**: 36

## Source Preview

```ts
'use client';

export interface CacheConfig {
    name: string;
    maxItems: number;
    maxSizeBytes: number;
    ttlMs: number;
    persistent?: boolean;
}

export interface Serializable {
    [key: string]: any;
}

export interface CachedItem<T> {
    data: T;
    timestamp: number;
    contentHash?: string;
    size: number;
}

export interface PersistentCacheData {
    timestamp: number;
    version: number;
    entries: [string, CachedItem<Serializable>][];
}

export interface CacheBackend<T> {
    get(key: string): T | undefined;
    set(key: string, value: T): void;
    delete(key: string): boolean;
    clear(): void;
    has(key: string): boolean;
    size: number;
    entries(): IterableIterator<[string, T]>;
    keys(): IterableIterator<string>;
}
```

## Overview

File located at `apps/web/client/src/components/store/editor/cache/types.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
