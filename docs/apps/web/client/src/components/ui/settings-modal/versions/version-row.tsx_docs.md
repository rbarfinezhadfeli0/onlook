# Documentation: version-row.tsx

## File Metadata
- **Path**: `apps/web/client/src/components/ui/settings-modal/versions/version-row.tsx`
- **Type**: TypeScript
- **Size**: 10012 bytes
- **Lines**: 244

## Source Preview

```tsx
import { observer } from 'mobx-react-lite';
import { useEffect, useRef, useState } from 'react';

import type { GitCommit } from '@onlook/git';
import { MessageCheckpointType } from '@onlook/models';
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';
import { Input } from '@onlook/ui/input';
import { toast } from '@onlook/ui/sonner';
import { Tooltip, TooltipContent, TooltipTrigger } from '@onlook/ui/tooltip';
import { cn } from '@onlook/ui/utils';
import { formatCommitDate, timeAgo } from '@onlook/utility';

import { useEditorEngine } from '@/components/store/editor';
import { restoreCheckpoint } from '@/components/store/editor/git';
import { useStateManager } from '@/components/store/state';

export enum VersionRowType {
    SAVED = 'saved',
    TODAY = 'today',
    PREVIOUS_DAYS = 'previous',
}

export const VersionRow = observer(
    ({
        commit,
        type,
        autoRename = false,
        onRename,
    }: {
        commit: GitCommit;
        type: VersionRowType;
        autoRename?: boolean;
        onRename?: () => void;
    }) => {
        const editorEngine = useEditorEngine();
        const stateManager = useStateManager();

        const inputRef = useRef<HTMLInputElement>(null);
        const [isRenaming, setIsRenaming] = useState(autoRename);
        const [commitDisplayName, setCommitDisplayName] = useState(
            commit.displayName ?? commit.message ?? 'Backup',
        );
        const [isCheckingOut, setIsCheckingOut] = useState(false);
        const [isCheckoutSuccess, setIsCheckoutSuccess] = useState(false);

        useEffect(() => {
            if (autoRename) {
                startRenaming();
            }
        }, [autoRename]);

        useEffect(() => {
            if (isCheckoutSuccess) {
                setTimeout(() => {
                    setIsCheckoutSuccess(false);
                }, 1000);
            }
        }, [isCheckoutSuccess]);

        const renderDate = () => {
            if (type === VersionRowType.TODAY) {
                return `${timeAgo(new Date(commit.timestamp * 1000))} ago`;
            }
            return formatCommitDate(commit.timestamp, {
                includeDate: type === VersionRowType.SAVED,
            });
        };

        const updateCommitDisplayName = async (name: string) => {
            const branchData = editorEngine.branches.activeBranchData;
            if (!branchData) {
                toast.error('No active branch');
                return;
            }

            const result = await branchData.sandbox.gitManager.addCommitNote(commit.oid, name);

            if (!result.success) {
                toast.error('Failed to rename backup');
                editorEngine.posthog.capture('versions_rename_commit_failed', {
                    commit: commit.oid,
                    newName: name,
                    error: result.error,
                });
                return;
            }

            toast.success('Backup renamed successfully!', {
                description: `Renamed to: "${name}"`,
            });

            editorEngine.posthog.capture('versions_rename_commit_success', {
                commit: commit.oid,
                newName: name,
            });
        };

        const startRenaming = () => {
            setIsRenaming(true);
```

## Overview

File located at `apps/web/client/src/components/ui/settings-modal/versions/version-row.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
