# Documentation: file-tree-row.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/sidebar/file-tree-row.tsx`
- **Type**: TypeScript
- **Size**: 994 bytes
- **Lines**: 25

## Source Preview

```tsx
import type { FileEntry } from '@onlook/file-system/hooks';
import { cn } from '@onlook/ui/utils';
import type { RowRendererProps } from 'react-arborist';

export const FileTreeRow = ({ attrs, children, isHighlighted }: RowRendererProps<FileEntry> & { isHighlighted: boolean }) => {
    return (
        <div
            {...attrs}
            className={cn(
                'outline-none h-6 cursor-pointer min-w-0 w-auto rounded',
                attrs['aria-selected'] ? [
                    'bg-red-500/90 dark:bg-red-500/90',
                    'text-primary dark:text-primary',
                ] : [
                    isHighlighted && 'bg-background-onlook text-foreground-primary',
                ],
                isHighlighted ?
                    'text-foreground-primary bg-red-500/90 hover:bg-red-500' :
                    'text-foreground-onlook/70 hover:bg-red-500/30 hover:text-foreground-primary'
            )}
        >
            {children}
        </div>
    );
};
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/sidebar/file-tree-row.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
