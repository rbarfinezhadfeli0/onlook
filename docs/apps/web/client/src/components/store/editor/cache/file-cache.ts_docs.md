# Documentation: file-cache.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/cache/file-cache.ts`
- **Type**: TypeScript
- **Size**: 7024 bytes
- **Lines**: 217

## Source Preview

```ts
'use client';

import type { SandboxDirectory, SandboxFile } from '@onlook/models';
import { UnifiedCacheManager } from './unified-cache';

export class FileCacheManager {
    private fileCache: UnifiedCacheManager<SandboxFile>;
    private directoryCache: UnifiedCacheManager<SandboxDirectory>;

    constructor(projectId: string, branchId: string) {
        this.fileCache = new UnifiedCacheManager({
            name: `${projectId}-${branchId}-sandbox-files`,
            maxItems: 500,
            maxSizeBytes: 50 * 1024 * 1024, // 50MB
            ttlMs: 1000 * 60 * 30, // 30 minutes
            persistent: true,
        });

        this.directoryCache = new UnifiedCacheManager({
            name: `${projectId}-${branchId}-sandbox-directories`,
            maxItems: 1000,
            maxSizeBytes: 5 * 1024 * 1024, // 5MB
            ttlMs: 1000 * 60 * 60, // 1 hour
            persistent: true,
        });
    }

    async init(): Promise<void> {
        await Promise.all([
            this.fileCache.init(),
            this.directoryCache.init(),
        ]);
    }

    // File cache methods
    hasFile(filePath: string): boolean {
        return this.fileCache.has(filePath);
    }

    getFile(filePath: string): SandboxFile | undefined {
        return this.fileCache.get(filePath);
    }

    setFile(file: SandboxFile, contentHash?: string): void {
        this.fileCache.set(file.path, file, contentHash);
    }

    deleteFile(filePath: string): boolean {
        return this.fileCache.delete(filePath);
    }

    // Directory cache methods
    hasDirectory(dirPath: string): boolean {
        return this.directoryCache.has(dirPath);
    }

    setDirectory(directory: SandboxDirectory): void {
        this.directoryCache.set(directory.path, directory);
    }

    deleteDirectory(dirPath: string): boolean {
        return this.directoryCache.delete(dirPath);
    }

    isFileLoaded(file: SandboxFile): boolean {
        return file && file.content !== null;
    }

    async readOrFetch(
        filePath: string,
        readFile: (path: string) => Promise<SandboxFile | null>,
    ): Promise<SandboxFile | null> {
        const cachedFile = this.getFile(filePath);
        if (cachedFile && cachedFile.content !== null) {
            return cachedFile;
        }

        const newFile = await readFile(filePath);
        if (newFile) {
            this.setFile(newFile);
        }
        return newFile;
    }

    async write(
        filePath: string,
        content: string | Uint8Array,
        writeFile: (path: string, content: string | Uint8Array) => Promise<boolean>,
    ): Promise<boolean> {
        try {
            const writeSuccess = await writeFile(filePath, content);
            if (writeSuccess) {
                const type = content instanceof Uint8Array ? 'binary' : 'text';
                const newFile: SandboxFile = {
                    type,
                    path: filePath,
                    content,
                } as SandboxFile;
                this.setFile(newFile);
            }
```

## Overview

File located at `apps/web/client/src/components/store/editor/cache/file-cache.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
