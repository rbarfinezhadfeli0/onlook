# Documentation: unsaved-changes-dialog.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/file-content/unsaved-changes-dialog.tsx`
- **Type**: TypeScript
- **Size**: 1474 bytes
- **Lines**: 40

## Source Preview

```tsx
import { Button } from '@onlook/ui/button';

interface UnsavedChangesDialogProps {
    onSave: () => Promise<void>;
    onDiscard: () => void;
    onCancel: () => void;
    fileCount?: number;
}

export function UnsavedChangesDialog({ onSave, onDiscard, onCancel, fileCount = 1 }: UnsavedChangesDialogProps) {
    const isMultiple = fileCount > 1;
    return (
        <div className="absolute top-4 left-1/2 z-50 -translate-x-1/2 bg-white dark:bg-zinc-800 border dark:border-zinc-700 shadow-lg rounded-lg p-4 w-[320px]">
            <div className="text-sm text-gray-800 dark:text-gray-100 mb-4">
                You have unsaved changes. Are you sure you want to close {isMultiple ? `${fileCount} files` : 'this file'}?
            </div>
            <div className="flex justify-end gap-1">
                <Button
                    onClick={onDiscard}
                    variant="ghost"
                    className="text-red hover:text-red"
                >
                    Discard
                </Button>
                <Button
                    onClick={onSave}
                    variant="ghost"
                    className="text-sm text-blue-500 hover:text-blue-500"
                >
                    Save
                </Button>
                <Button
                    variant="ghost"
                    onClick={onCancel}
                >
                    Cancel
                </Button>
            </div>
        </div>
    );
}
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/file-content/unsaved-changes-dialog.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
