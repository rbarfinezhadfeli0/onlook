# Documentation: window-actions-group.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/frame-selected/window-actions-group.tsx`
- **Type**: TypeScript
- **Size**: 2615 bytes
- **Lines**: 70

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import type { FrameData } from '@/components/store/editor/frames';
import { Icons } from '@onlook/ui/icons';
import { useState } from 'react';
import { HoverOnlyTooltip } from '../hover-tooltip';
import { ToolbarButton } from '../toolbar-button';

export function WindowActionsGroup({ frameData }: { frameData: FrameData }) {
    const editorEngine = useEditorEngine();
    const [isDeleting, setIsDeleting] = useState(false);
    const [isDuplicating, setIsDuplicating] = useState(false);

    const duplicateWindow = async () => {
        setIsDuplicating(true);
        try {
            if (frameData?.frame.id) {
                await editorEngine.frames.duplicate(frameData.frame.id);
            }
        } catch (error) {
            console.error(error);
        } finally {
            setIsDuplicating(false);
        }
    };

    const deleteWindow = async () => {
        setIsDeleting(true);
        try {
            if (frameData?.frame.id) {
                await editorEngine.frames.delete(frameData.frame.id);
            }
        } catch (error) {
            console.error(error);
        } finally {
            setIsDeleting(false);
        }
    };

    return (
        <>
            <HoverOnlyTooltip content="Duplicate Frame" side="bottom" sideOffset={10}>
                <ToolbarButton
                    className="flex items-center w-9"
                    onClick={duplicateWindow}
                    disabled={isDuplicating}
                >
                    {isDuplicating ? (
                        <Icons.LoadingSpinner className="size-4 min-size-4 animate-spin" />
                    ) : (
                        <Icons.Copy className="size-4 min-size-4" />
                    )}
                </ToolbarButton>
            </HoverOnlyTooltip>
            {editorEngine.frames.canDelete() && (
                <HoverOnlyTooltip content="Delete Frame" side="bottom" sideOffset={10}>
                    <ToolbarButton
                        className="flex items-center w-9"
                        disabled={!editorEngine.frames.canDelete() || isDeleting}
                        onClick={deleteWindow}
                    >
                        {isDeleting ? (
                            <Icons.LoadingSpinner className="size-4 min-size-4 animate-spin" />
                        ) : (
                            <Icons.Trash className="size-4 min-size-4" />
                        )}
                    </ToolbarButton>
                </HoverOnlyTooltip>
            )}
        </>
    );
} 
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/editor-bar/frame-selected/window-actions-group.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
