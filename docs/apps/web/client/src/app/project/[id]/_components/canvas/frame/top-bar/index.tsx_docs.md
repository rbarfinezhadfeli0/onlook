# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/canvas/frame/top-bar/index.tsx`
- **Type**: TypeScript
- **Size**: 10775 bytes
- **Lines**: 225

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import type { Frame } from '@onlook/models';
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';
import { cn } from '@onlook/ui/utils';
import { observer } from 'mobx-react-lite';
import Link from 'next/link';
import { useEffect, useRef, useState } from 'react';
import { HoverOnlyTooltip } from '../../../editor-bar/hover-tooltip';
import { BranchDisplay } from './branch';
import { createMouseMoveHandler } from './helpers';
import { PageSelector } from './page-selector';

export const TopBar = observer(
    ({ frame, isInDragSelection = false }: { frame: Frame; isInDragSelection?: boolean }) => {
        const editorEngine = useEditorEngine();
        const isSelected = editorEngine.frames.isSelected(frame.id);
        const topBarRef = useRef<HTMLDivElement>(null);
        const toolBarRef = useRef<HTMLDivElement>(null);
        const [shouldShowExternalLink, setShouldShowExternalLink] = useState(true);
        const mouseDownRef = useRef<{ x: number; y: number; time: number } | null>(null);

        useEffect(() => {
            const calculateVisibility = () => {
                if (!topBarRef.current || !toolBarRef.current || !isSelected) {
                    setShouldShowExternalLink(false);
                    return;
                }

                const topBarWidth = topBarRef.current.clientWidth;
                const toolBarWidth = toolBarRef.current.clientWidth;
                const scale = editorEngine.canvas.scale;

                // Both toolbar and external link are scaled down by (1/scale)
                // So their visual widths are: actualWidth / scale
                const visualToolBarWidth = toolBarWidth / scale;
                const visualExternalLinkWidth = 32 / scale; // Button is ~32px, scaled down
                const padding = 10 / scale; // Some padding between elements, also scaled

                // Calculate if there's enough space for both toolbar and external link
                // Add extra buffer to hide the external link before it gets too cramped
                const totalNeededWidth = visualToolBarWidth + visualExternalLinkWidth + padding;
                const hasEnoughSpace = topBarWidth >= totalNeededWidth;

                setShouldShowExternalLink(hasEnoughSpace);
            };

            // Calculate on mount and when dependencies change
            calculateVisibility();

            // Recalculate when the window resizes or canvas scale changes
            const handleResize = () => calculateVisibility();
            window.addEventListener('resize', handleResize);

            return () => window.removeEventListener('resize', handleResize);
        }, [isSelected, editorEngine.canvas.scale, frame.dimension.width]);

        const handleMouseDown = (e: React.MouseEvent<HTMLDivElement, MouseEvent>) => {
            // Ignore right clicks or other button presses
            if (e.button !== 0) return;

            // Prevent text selection and default behaviors
            e.preventDefault();

            mouseDownRef.current = {
                x: e.clientX,
                y: e.clientY,
                time: Date.now()
            };

            // If not multiselect and the clicked frame is not selected, select it first
            if (!editorEngine.frames.isSelected(frame.id) && !e.shiftKey) {
                editorEngine.frames.select([frame], false);
            }

            // Capture the selected frames after a possible selection update
            const selectedFrames = editorEngine.frames.selected.map((frameData) => frameData.frame);
            const framesToMove = selectedFrames.length > 0 ? selectedFrames : [frame];

            createMouseMoveHandler(e, {
                editorEngine,
                selectedFrames: framesToMove,
                clearElements
            });
        };

        const clearElements = () => {
            editorEngine.elements.clear();
            editorEngine.overlay.clearUI();
        };

        const handleReload = () => {
            editorEngine.frames.reloadView(frame.id);
        };

        const handleGoBack = async () => {
            await editorEngine.frames.goBack(frame.id);
        };

        const handleGoForward = async () => {
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/canvas/frame/top-bar/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
