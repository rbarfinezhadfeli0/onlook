# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/index.tsx`
- **Type**: TypeScript
- **Size**: 738 bytes
- **Lines**: 17

## Source Preview

```tsx
import { useEditorEngine } from "@/components/store/editor";
import { EditorMode } from "@onlook/models";
import { cn } from "@onlook/ui/utils";
import { observer } from "mobx-react-lite";
import { CodePanel } from "./code-panel";
import { DesignPanel } from "./design-panel";

export const LeftPanel = observer(() => {
    const editorEngine = useEditorEngine();
    return <>
        <div className={cn('size-full', editorEngine.state.editorMode !== EditorMode.DESIGN && editorEngine.state.editorMode !== EditorMode.PAN && 'hidden')}>
            <DesignPanel />
        </div>
        <div className={cn('size-full', editorEngine.state.editorMode !== EditorMode.CODE && 'hidden')}>
            <CodePanel />
        </div>
    </>;
});
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
