# file-cache.ts

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/components/store/editor/cache/file-cache.ts`
- **Extension**: .ts
- **Size**: 7,024 characters, 622 words, 218 lines
- **Language**: typescript

## Original Source

```typescript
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
            return writeSuccess;
        } catch (error) {
            console.error(`Error writing file ${filePath}:`, error);
            return false;
        }
    }

    rename(oldPath: string, newPath: string): void {
        const oldFile = this.getFile(oldPath);
        if (oldFile) {
            const newFile = { ...oldFile, path: newPath };
            this.setFile(newFile);
            this.deleteFile(oldPath);
        }
    }

    renameDirectory(oldPath: string, newPath: string): void {
        // Normalize paths to handle trailing slash edge cases
        const normalizeDir = (path: string): string => {
            if (path === '/' || path === '') return '/';
            const normalized = path.replace(/\/+$/, ''); // Remove trailing slashes
            return normalized === '' ? '/' : normalized;
        };

        const normalizedOldPath = normalizeDir(oldPath);
        const normalizedNewPath = normalizeDir(newPath);

        // No-op when paths are identical
        if (normalizedOldPath === normalizedNewPath) {
            return;
        }

        // Guard against renaming root directory
        if (normalizedOldPath === '/') {
            throw new Error('Cannot rename root directory');
        }

        // Create prefix for matching files (handle root case)
        const prefix = normalizedOldPath === '/' ? '/' : normalizedOldPath + '/';

        // Update all files in the directory
        for (const [filePath, file] of this.fileCache.entries()) {
            if (filePath.startsWith(prefix)) {
                const relativePath = filePath.substring(prefix.length);
                const newFilePath = normalizedNewPath === '/'
                    ? '/' + relativePath
                    : normalizedNewPath + '/' + relativePath;
                const updatedFile = { ...file, path: newFilePath };
                this.setFile(updatedFile);
                this.deleteFile(filePath);
            }
        }

        // Update all nested directories in the directory
        for (const [dirPath, directory] of this.directoryCache.entries()) {
            if (dirPath.startsWith(prefix)) {
                const relativePath = dirPath.substring(prefix.length);
                const newDirPath = normalizedNewPath === '/'
                    ? '/' + relativePath
                    : normalizedNewPath + '/' + relativePath;
                const updatedDirectory = { ...directory, path: newDirPath };
                this.setDirectory(updatedDirectory);
                this.deleteDirectory(dirPath);
            }
        }

        // Update directory entry using normalized paths
        const directory = this.directoryCache.get(normalizedOldPath);
        if (directory) {
            const newDirectory = { ...directory, path: normalizedNewPath };
            this.setDirectory(newDirectory);
            this.deleteDirectory(normalizedOldPath);
        }
    }

    listAllFiles(): string[] {
        return Array.from(this.fileCache.keys());
    }

    listAllDirectories(): string[] {
        return Array.from(this.directoryCache.keys());
    }

    writeEmptyFile(filePath: string, type: 'binary'): void {
        if (this.hasFile(filePath)) {
            return;
        }

        const emptyFile: SandboxFile = {
            type,
            path: filePath,
            content: null,
        };
        this.setFile(emptyFile);
    }

    async clear(): Promise<void> {
        try {
            this.fileCache.clear();
            this.directoryCache.clear();

            await Promise.all([
                this.fileCache.clearPersistent(),
                this.directoryCache.clearPersistent(),
            ]);
        } catch (error) {
            console.error('Error clearing file cache persistent storage:', error);
        }
    }

    get fileCount(): number {
        return this.fileCache.size;
    }

    get directoryCount(): number {
        return this.directoryCache.size;
    }
}
```

## High-Level Overview

This file is located at `apps/web/client/src/components/store/editor/cache/file-cache.ts` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Classes

- `FileCacheManager`

### Dependencies/Imports

- `./unified-cache`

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
