# Documentation: multi-branch-revert-modal.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/chat-messages/multi-branch-revert-modal.tsx`
- **Type**: TypeScript
- **Size**: 6965 bytes
- **Lines**: 174

## Source Preview

```tsx
'use client';

import { useState } from 'react';

import type { GitMessageCheckpoint } from '@onlook/models';
import { Button } from '@onlook/ui/button';
import {
    Dialog,
    DialogContent,
    DialogDescription,
    DialogFooter,
    DialogHeader,
    DialogTitle,
} from '@onlook/ui/dialog';
import { Icons } from '@onlook/ui/icons';
import { toast } from '@onlook/ui/sonner';
import { cn } from '@onlook/ui/utils';

import { useEditorEngine } from '@/components/store/editor';
import { restoreCheckpoint } from '@/components/store/editor/git';

interface MultiBranchRevertModalProps {
    open: boolean;
    onOpenChange: (open: boolean) => void;
    checkpoints: GitMessageCheckpoint[];
}

export const MultiBranchRevertModal = ({
    open,
    onOpenChange,
    checkpoints,
}: MultiBranchRevertModalProps) => {
    const editorEngine = useEditorEngine();
    const [selectedBranchIds, setSelectedBranchIds] = useState<string[]>([]);
    const [isRestoring, setIsRestoring] = useState(false);

    const allAreSelected = selectedBranchIds.length === checkpoints.length;

    const toggleBranch = (branchId: string) => {
        setSelectedBranchIds((prev) =>
            prev.includes(branchId) ? prev.filter((id) => id !== branchId) : [...prev, branchId],
        );
    };

    const selectAll = () => {
        setSelectedBranchIds(
            checkpoints.map((cp) => cp.branchId).filter((id): id is string => !!id),
        );
    };

    const selectNone = () => {
        setSelectedBranchIds([]);
    };

    const handleRevert = async () => {
        try {
            if (selectedBranchIds.length === 0) {
                toast.error('Please select at least one branch to revert');
                return;
            }

            setIsRestoring(true);

            const restorePromises = selectedBranchIds.map(async (branchId) => {
                const checkpoint = checkpoints.find((cp) => cp.branchId === branchId);
                if (!checkpoint) {
                    return { success: false };
                }
                return restoreCheckpoint(checkpoint, editorEngine);
            });

            const results = await Promise.all(restorePromises);
            const successCount = results.filter((r) => r.success).length;
            const failCount = results.length - successCount;

            if (failCount > 0) {
                toast.error('Failed to restore all selected branches');
            }
        } catch (error) {
            toast.error('Failed to restore branches', {
                description: error instanceof Error ? error.message : 'Unknown error',
            });
        } finally {
            setIsRestoring(false);
            onOpenChange(false);
            setSelectedBranchIds([]);
        }
    };

    return (
        <Dialog open={open} onOpenChange={onOpenChange}>
            <DialogContent className="max-w-md">
                <DialogHeader>
                    <DialogTitle>Restore Multiple Branches</DialogTitle>
                    <DialogDescription className="pt-2">
                        Select the branches you want to restore to their previous state.
                    </DialogDescription>
                </DialogHeader>
                <div className="flex flex-col gap-2 py-4">
                    <div className="mb-1 flex justify-end gap-1">
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/chat-messages/multi-branch-revert-modal.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
