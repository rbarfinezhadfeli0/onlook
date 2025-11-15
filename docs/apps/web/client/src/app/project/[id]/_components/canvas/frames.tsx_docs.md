# Documentation: frames.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/canvas/frames.tsx`
- **Type**: TypeScript
- **Size**: 790 bytes
- **Lines**: 23

## Source Preview

```tsx
'use client';

import { useEditorEngine } from '@/components/store/editor';
import type { FrameData } from '@/components/store/editor/frames';
import { observer } from 'mobx-react-lite';
import { FrameView } from './frame';

export const Frames = observer(({ framesInDragSelection }: { framesInDragSelection: Set<string> }) => {
    const editorEngine = useEditorEngine();
    const frames = editorEngine.frames.getAll();

    return (
        <div className="grid grid-flow-col gap-72">
            {frames.map((frame: FrameData) => (
                <FrameView 
                    key={frame.frame.id} 
                    frame={frame.frame} 
                    isInDragSelection={framesInDragSelection.has(frame.frame.id)}
                />
            ))}
        </div>
    );
});
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/canvas/frames.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
