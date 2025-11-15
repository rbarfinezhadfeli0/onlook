# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/index.tsx`
- **Type**: TypeScript
- **Size**: 24979 bytes
- **Lines**: 628

## Source Preview

```tsx
'use client';

import { useEditorEngine } from '@/components/store/editor';
import { hashContent } from '@/services/sync-engine/sync-engine';
import { EditorView } from '@codemirror/view';
import { useDirectory, useFile } from '@onlook/file-system/hooks';
import { MessageContextType } from '@onlook/models';
import { toast } from '@onlook/ui/sonner';
import { pathsEqual } from '@onlook/utility';
import { motion } from 'motion/react';
import { forwardRef, memo, useCallback, useEffect, useImperativeHandle, useRef, useState } from 'react';
import { CodeEditorArea } from './file-content';
import { FileTabs } from './file-tabs';
import { CodeControls } from './header-controls';
import { useCodeNavigation } from './hooks/use-code-navigation';
import type { BinaryEditorFile, EditorFile, TextEditorFile } from './shared/types';
import { isDirty } from './shared/utils';
import { FileTree } from './sidebar/file-tree';

// Keep the number of opened files below the soft limit to avoid performance issues
const SOFT_MAX_OPENED_FILES = 7;

export interface CodeTabRef {
    hasUnsavedChanges: boolean;
    getCurrentPath: () => string;
    handleSaveFile: () => Promise<void>;
    refreshFileTree: () => void;
    handleCreateFile: (filePath: string, content?: string | Uint8Array) => Promise<void>;
    handleCreateFolder: (folderPath: string) => Promise<void>;
}

interface CodeTabProps {
    projectId: string;
    branchId: string;
}

const createEditorFile = async (filePath: string, content: string | Uint8Array): Promise<EditorFile> => {
    const isBinary = content instanceof Uint8Array;

    if (isBinary) {
        return {
            path: filePath,
            content: content,
            type: 'binary',
            originalHash: null,
        } satisfies BinaryEditorFile;
    } else if (typeof content === 'string') {
        const originalHash = await hashContent(content);
        return {
            path: filePath,
            content: content,
            type: 'text',
            originalHash,
        } as TextEditorFile;
    } else {
        throw new Error('Invalid content type');
    }
}

export const CodeTab = memo(forwardRef<CodeTabRef, CodeTabProps>(({ projectId, branchId }, ref) => {
    const editorEngine = useEditorEngine();
    const editorViewsRef = useRef<Map<string, EditorView>>(new Map());
    const navigationTarget = useCodeNavigation();

    const [selectedFilePath, setSelectedFilePath] = useState<string | null>(null);
    const [activeEditorFile, setActiveEditorFile] = useState<EditorFile | null>(null);
    const [openedEditorFiles, setOpenedEditorFiles] = useState<EditorFile[]>([]);
    const [showLocalUnsavedDialog, setShowLocalUnsavedDialog] = useState(false);
    const [filesToClose, setFilesToClose] = useState<string[]>([]);
    const [isSidebarOpen, setIsSidebarOpen] = useState(false);
    const [editorSelection, setEditorSelection] = useState<{ from: number; to: number; text: string } | null>(null);

    // This is a workaround to allow code controls to access the hasUnsavedChanges state
    const [hasUnsavedChanges, setHasUnsavedChanges] = useState(false);
    const branchData = editorEngine.branches.getBranchDataById(branchId);
    const {
        entries: fileEntries,
        loading: filesLoading,
    } = useDirectory(projectId, branchId, '/');

    const {
        content: loadedContent,
    } = useFile(projectId, branchId, selectedFilePath || '');

    // React to loadedContent changes - build local EditorFile and manage opened files
    useEffect(() => {
        if (!selectedFilePath || !loadedContent) return;

        const processFile = async () => {
            const newLocalFile = await createEditorFile(selectedFilePath, loadedContent);
            const existingFileIndex = openedEditorFiles.findIndex(f => pathsEqual(f.path, selectedFilePath));

            if (existingFileIndex >= 0) {
                updateExistingFile(existingFileIndex, newLocalFile);
            } else {
                addNewFile(newLocalFile);
            }
        };

        const updateExistingFile = (index: number, newFile: EditorFile) => {
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
