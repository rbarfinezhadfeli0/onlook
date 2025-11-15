# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/canvas/index.tsx`
- **Type**: TypeScript
- **Size**: 12076 bytes
- **Lines**: 312

## Source Preview

```tsx
'use client';

import { useEditorEngine } from '@/components/store/editor';
import { EditorAttributes } from '@onlook/constants';
import { EditorMode } from '@onlook/models';
import { throttle } from 'lodash';
import { observer } from 'mobx-react-lite';
import { useCallback, useEffect, useMemo, useRef, useState } from 'react';
import { Frames } from './frames';
import { HotkeysArea } from './hotkeys';
import { Overlay } from './overlay';
import { DragSelectOverlay } from './overlay/drag-select';
import { PanOverlay } from './overlay/pan';
import { RecenterCanvasButton } from './recenter-canvas-button';
import { getFramesInSelection, getSelectedFrameData } from './selection-utils';

const ZOOM_SENSITIVITY = 0.006;
const PAN_SENSITIVITY = 0.52;
const MIN_ZOOM = 0.1;
const MAX_ZOOM = 3;
const MAX_X = 10000;
const MAX_Y = 10000;
const MIN_X = -5000;
const MIN_Y = -5000;

export const Canvas = observer(() => {
    const editorEngine = useEditorEngine();
    const containerRef = useRef<HTMLDivElement>(null);
    const scale = editorEngine.canvas.scale;
    const position = editorEngine.canvas.position;
    const [isDragSelecting, setIsDragSelecting] = useState(false);
    const [dragSelectStart, setDragSelectStart] = useState({ x: 0, y: 0 });
    const [dragSelectEnd, setDragSelectEnd] = useState({ x: 0, y: 0 });
    const [framesInSelection, setFramesInSelection] = useState<Set<string>>(new Set());

    const handleCanvasMouseDown = (event: React.MouseEvent<HTMLDivElement>) => {
        if (event.target !== containerRef.current) {
            return;
        }

        // Start drag selection only in design mode and left mouse button
        if (event.button !== 0) {
            return;
        }

        // Switch to chat mode when clicking on empty canvas space during code editing
        if (editorEngine.state.editorMode === EditorMode.CODE) {
            editorEngine.state.editorMode = EditorMode.DESIGN;
            return
        }
        if (editorEngine.state.editorMode === EditorMode.DESIGN) {
            const rect = containerRef.current.getBoundingClientRect();
            const x = event.clientX - rect.left;
            const y = event.clientY - rect.top;

            setIsDragSelecting(true);
            setDragSelectStart({ x, y });
            setDragSelectEnd({ x, y });
            setFramesInSelection(new Set());

            // Set a flag in the editor engine to suppress hover effects
            editorEngine.state.isDragSelecting = true;

            // Clear existing selections if not shift-clicking
            if (!event.shiftKey) {
                editorEngine.clearUI();
                editorEngine.frames.deselectAll();
            }

        } else {
            // Only clear UI for left clicks that don't start drag selection
            editorEngine.clearUI();
        }
    };

    const updateFramesInSelection = useCallback((start: { x: number; y: number }, end: { x: number; y: number }) => {
        const intersectingFrameIds = getFramesInSelection(
            editorEngine,
            start,
            end,
            position,
            scale
        );
        setFramesInSelection(new Set(intersectingFrameIds));
    }, [position, scale, editorEngine]);

    const handleCanvasMouseMove = useCallback(
        throttle((event: React.MouseEvent<HTMLDivElement>) => {
            if (!isDragSelecting || !containerRef.current) {
                return;
            }

            const rect = containerRef.current.getBoundingClientRect();
            const x = event.clientX - rect.left;
            const y = event.clientY - rect.top;
            setDragSelectEnd({ x, y });

            // Update frames in selection for visual feedback
            updateFramesInSelection(dragSelectStart, { x, y });
        }, 16), // ~60fps
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/canvas/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
