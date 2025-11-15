# Documentation: code.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/buttons/code.tsx`
- **Type**: TypeScript
- **Size**: 1425 bytes
- **Lines**: 37

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { EditorMode } from '@onlook/models';
import { Icons } from '@onlook/ui/icons';
import { cn } from '@onlook/ui/utils';
import { observer } from 'mobx-react-lite';

export const OverlayOpenCode = observer(({ isInputting }: { isInputting: boolean }) => {
    const editorEngine = useEditorEngine();
    const isDevMode = editorEngine.state.editorMode === EditorMode.CODE;
    const oid = editorEngine.elements.selected[0]?.oid;

    if (isDevMode || isInputting || !oid) {
        return null;
    }

    const handleCodeButtonClick = async () => {
        await editorEngine.ide.openCodeBlock(oid)
    };

    return (
        <div
            className={cn(
                'rounded-xl backdrop-blur-lg transition-all duration-300',
                'shadow-xl shadow-background-secondary/50',
                'bg-background-secondary/85 dark:bg-background/85 border-foreground-secondary/20 hover:border-foreground-secondary/50 p-0.5',
                'border flex relative',
            )}
        >
            <button
                onClick={handleCodeButtonClick}
                className="rounded-lg hover:text-foreground-primary transition-colors px-1.5 py-1.5 flex flex-row items-center gap-2 w-full"
                title="Open in Code"
            >
                <Icons.Code className="w-4 h-4" />
            </button>
        </div>
    )
});
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/buttons/code.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
