# Documentation: gesture.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/canvas/frame/gesture.tsx`
- **Type**: TypeScript
- **Size**: 9455 bytes
- **Lines**: 235

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import type { FrameData } from '@/components/store/editor/frames';
import { getRelativeMousePositionToFrameView } from '@/components/store/editor/overlay/utils';
import type { DomElement, ElementPosition, Frame } from '@onlook/models';
import { EditorMode, InsertMode, MouseAction } from '@onlook/models';
import { toast } from '@onlook/ui/sonner';
import { cn } from '@onlook/ui/utils';
import throttle from 'lodash/throttle';
import { observer } from 'mobx-react-lite';
import { useCallback, useEffect, useMemo } from 'react';
import { RightClickMenu } from '../../right-click-menu';

export const GestureScreen = observer(({ frame, isResizing }: { frame: Frame, isResizing: boolean }) => {
    const editorEngine = useEditorEngine();

    const getFrameData: () => FrameData | null = useCallback(() => {
        return editorEngine.frames.get(frame.id);
    }, [editorEngine.frames, frame.id]);

    const getRelativeMousePosition = useCallback(
        (e: React.MouseEvent<HTMLDivElement>): ElementPosition => {
            const frameData = getFrameData();
            if (!frameData?.view) {
                return { x: 0, y: 0 };
            }
            return getRelativeMousePositionToFrameView(e, frameData.view);
        },
        [getFrameData],
    );

    const handleMouseEvent = useCallback(
        async (e: React.MouseEvent<HTMLDivElement>, action: MouseAction) => {
            try {
                const frameData = getFrameData();
                if (!frameData?.view) {
                    throw new Error('Frame view not found');
                }
                const pos = getRelativeMousePosition(e);
                const shouldGetStyle = [MouseAction.MOUSE_DOWN, MouseAction.DOUBLE_CLICK].includes(
                    action,
                );
                const el: DomElement = await frameData.view.getElementAtLoc(
                    pos.x,
                    pos.y,
                    shouldGetStyle,
                );
                if (!el) {
                    throw new Error('No element found');
                }

                switch (action) {
                    case MouseAction.MOVE:
                        editorEngine.elements.mouseover(el);
                        if (e.altKey) {
                            if (editorEngine.state.insertMode !== InsertMode.INSERT_IMAGE) {
                                editorEngine.overlay.showMeasurement();
                            }
                        } else {
                            editorEngine.overlay.removeMeasurement();
                        }
                        break;
                    case MouseAction.MOUSE_DOWN:
                        if (el.tagName.toLocaleLowerCase() === 'body') {
                            editorEngine.frames.select([frame], e.shiftKey);
                            return;
                        }
                        // Ignore right-clicks
                        if (e.button == 2) {
                            break;
                        }
                        if (editorEngine.text.isEditing) {
                            await editorEngine.text.end();
                        }
                        if (e.shiftKey) {
                            editorEngine.elements.shiftClick(el);
                        } else {
                            editorEngine.elements.click([el]);
                        }
                        break;
                    case MouseAction.DOUBLE_CLICK:
                        if (el.oid) {
                            editorEngine.ide.openCodeBlock(el.oid);
                        } else {
                            toast.error('Cannot find element in code panel');
                            return;
                        }
                        break;
                }
            } catch (error) {
                console.error('Error handling mouse event:', error);
                return;
            }
        },
        [getRelativeMousePosition, editorEngine],
    );

    const throttledMouseMove = useMemo(() =>
        throttle(async (e: React.MouseEvent<HTMLDivElement>) => {
            // Skip hover events during drag selection
            if (editorEngine.state.isDragSelecting) {
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/canvas/frame/gesture.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
