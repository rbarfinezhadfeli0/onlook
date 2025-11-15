# Documentation: file-tree.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/sidebar/file-tree.tsx`
- **Type**: TypeScript
- **Size**: 9214 bytes
- **Lines**: 239

## Source Preview

```tsx
'use client';

import { type FileEntry } from '@onlook/file-system/hooks';
import { pathsEqual } from '@onlook/utility';
import React, { useEffect, useMemo, useRef, useState } from 'react';
import { NodeApi, Tree, type RowRendererProps, type TreeApi } from 'react-arborist';
import useResizeObserver from 'use-resize-observer';
import { FileTreeNode } from './file-tree-node';
import { FileTreeRow } from './file-tree-row';
import { FileTreeSearch } from './file-tree-search';

interface FileTreeProps {
    onFileSelect: (filePath: string, searchTerm?: string) => void;
    onDeleteFile: (path: string) => void;
    onRenameFile: (oldPath: string, newName: string) => void;
    onRefresh: () => void;
    fileEntries: FileEntry[];
    isLoading: boolean;
    selectedFilePath: string | null | undefined;
    onAddToChat: (filePath: string) => void;
}

export const FileTree = ({
    onFileSelect,
    onDeleteFile,
    onRenameFile,
    onRefresh,
    fileEntries,
    isLoading,
    selectedFilePath,
    onAddToChat
}: FileTreeProps) => {
    const treeRef = useRef<TreeApi<FileEntry>>(null);
    const inputRef = useRef<HTMLInputElement>(null);
    const [searchQuery, setSearchQuery] = useState('');
    const [highlightedIndex, setHighlightedIndex] = useState<number | null>(null);
    const { ref: resizeObserverRef, width: filesWidth, height: filesHeight } = useResizeObserver();

    // Create flat entry index for efficient operations
    const flatEntryIndex = useMemo(() => {
        const flatIndex = new Map<string, FileEntry>();

        const flattenEntries = (entries: FileEntry[]) => {
            for (const entry of entries) {
                flatIndex.set(entry.path, entry);
                if (entry.children) {
                    flattenEntries(entry.children);
                }
            }
        };

        flattenEntries(fileEntries);
        return flatIndex;
    }, [fileEntries]);

    // Sync tree selection with selected file
    useEffect(() => {
        if (!treeRef.current || !fileEntries.length) {
            return;
        }

        if (!selectedFilePath) {
            // Clear selection when no file is selected
            treeRef.current.deselectAll();
            return;
        }

        // Find the entry that matches the file using robust path comparison
        let targetEntry: FileEntry | null = null;
        for (const [path, entry] of flatEntryIndex) {
            if (!entry.isDirectory && pathsEqual(path, selectedFilePath)) {
                targetEntry = entry;
                break;
            }
        }
        if (targetEntry) {
            treeRef.current.select(targetEntry.path);
            treeRef.current.scrollTo(targetEntry.path);
        }
    }, [selectedFilePath, fileEntries, flatEntryIndex]);

    const filteredFiles = useMemo(() => {
        if (!searchQuery.trim()) {
            return fileEntries;
        }

        const searchLower = searchQuery.toLowerCase();
        const matchingPaths = new Set<string>();

        // Find all matching entries using flat index
        for (const [path, entry] of flatEntryIndex) {
            const nameMatches = entry.name.toLowerCase().includes(searchLower);
            const pathMatches = path.toLowerCase().includes(searchLower);

            if (nameMatches || pathMatches) {
                matchingPaths.add(path);

                // Add all parent paths to ensure they're included
                const pathSegments = path.split('/').filter(Boolean);
                for (let i = 1; i < pathSegments.length; i++) {
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/sidebar/file-tree.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
