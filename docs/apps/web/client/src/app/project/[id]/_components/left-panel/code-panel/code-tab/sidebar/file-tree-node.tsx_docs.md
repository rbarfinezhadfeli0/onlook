# Documentation: file-tree-node.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/sidebar/file-tree-node.tsx`
- **Type**: TypeScript
- **Size**: 9132 bytes
- **Lines**: 250

## Source Preview

```tsx
'use client';

import type { FileEntry } from '@onlook/file-system/hooks';
import {
    AlertDialog,
    AlertDialogAction,
    AlertDialogCancel,
    AlertDialogContent,
    AlertDialogDescription,
    AlertDialogFooter,
    AlertDialogHeader,
    AlertDialogTitle
} from '@onlook/ui/alert-dialog';
import {
    ContextMenu,
    ContextMenuContent,
    ContextMenuItem,
    ContextMenuSeparator,
    ContextMenuTrigger,
} from '@onlook/ui/context-menu';
import { Icons } from '@onlook/ui/icons';
import { cn } from '@onlook/ui/utils';
import { motion } from 'motion/react';
import { useEffect, useRef, useState, type CSSProperties, type KeyboardEvent, type MouseEvent, type ReactElement } from 'react';
import type { NodeApi } from 'react-arborist';
import { FileIcon } from './file-icon';

interface FileTreeNodeProps {
    node: NodeApi<FileEntry>;
    style: CSSProperties;
    onFileSelect: (filePath: string, searchTerm?: string) => void;
    onRenameFile: (oldPath: string, newPath: string) => void;
    onDeleteFile: (path: string) => void;
    onAddToChat: (filePath: string) => void;
}

export const FileTreeNode = ({
    node, style, onFileSelect, onRenameFile, onDeleteFile, onAddToChat
}: FileTreeNodeProps) => {
    const [isEditing, setIsEditing] = useState(false);
    const [editingName, setEditingName] = useState(node.data.name);
    const [showDeleteDialog, setShowDeleteDialog] = useState(false);
    const inputRef = useRef<HTMLInputElement>(null);
    const isDirectory = node.data.isDirectory;

    const handleClick = (e: MouseEvent) => {
        if (isEditing) return;

        if (isDirectory) {
            node.toggle();
            return;
        }
        if (onFileSelect) {
            onFileSelect(node.data.path);
        }
        // Select the node in the tree
        node.select();
    };

    const handleRename = () => {
        if (node.data.isDirectory) return;
        if (isEditing) return;

        setIsEditing(true);
        setEditingName(node.data.name);
    };

    useEffect(() => {
        const input = inputRef.current;
        if (!input) {
            return;
        }

        if (!isEditing) {
            return;
        }

        // Don't focus if already focused
        if (document.activeElement === input) {
            return;
        }

        input.focus();
        const filename = node.data.name;
        const lastDotIndex = filename.lastIndexOf('.');
        if (lastDotIndex > 0 && !isDirectory) {
            // Select from start to before the last dot (extension)
            input?.setSelectionRange(0, lastDotIndex);
        } else {
            // If no extension or is directory, select all
            input?.select();
        }
    }, [inputRef.current]);

    const handleBlur = () => {
        if (editingName.trim() && editingName !== node.data.name) {
            const newPath = node.data.path.replace(node.data.name, editingName.trim());
            onRenameFile(node.data.path, newPath);
        }
        setIsEditing(false);
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/sidebar/file-tree-node.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
