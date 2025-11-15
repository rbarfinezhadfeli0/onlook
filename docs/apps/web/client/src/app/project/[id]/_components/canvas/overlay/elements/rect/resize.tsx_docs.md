# Documentation: resize.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/rect/resize.tsx`
- **Type**: TypeScript
- **Size**: 18908 bytes
- **Lines**: 573

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { adaptValueToCanvas } from '@/components/store/editor/overlay/utils';
import { colors } from '@onlook/ui/tokens';
import React from 'react';

enum ResizeHandlePosition {
    TOP = 'top',
    RIGHT = 'right',
    BOTTOM = 'bottom',
    LEFT = 'left',
    TOP_LEFT = 'top-left',
    TOP_RIGHT = 'top-right',
    BOTTOM_RIGHT = 'bottom-right',
    BOTTOM_LEFT = 'bottom-left',
}

interface HandleProps {
    x: number;
    y: number;
    color: string;
    position: ResizeHandlePosition;
    styles: Record<string, string>;
    handleMouseDown: (
        startEvent: React.MouseEvent,
        position: ResizeHandlePosition,
        styles: Record<string, string>,
    ) => void;
}

const getCursorStyle = (position: ResizeHandlePosition): string => {
    switch (position) {
        case 'top':
        case 'bottom':
            return 'ns-resize';
        case 'left':
        case 'right':
            return 'ew-resize';
        case 'top-left':
        case 'bottom-right':
            return 'nwse-resize';
        case 'top-right':
        case 'bottom-left':
            return 'nesw-resize';
        default:
            return 'pointer';
    }
};

const createCaptureOverlay = (startEvent: React.MouseEvent) => {
    const captureOverlay = document.createElement('div');
    captureOverlay.style.position = 'fixed';
    captureOverlay.style.top = '0';
    captureOverlay.style.left = '0';
    captureOverlay.style.width = '100%';
    captureOverlay.style.height = '100%';
    captureOverlay.style.cursor = window.getComputedStyle(startEvent.currentTarget).cursor;
    captureOverlay.style.zIndex = '9999';
    document.body.appendChild(captureOverlay);
    return captureOverlay;
};

interface ResizeDimensions {
    width: number;
    height: number;
}

const calculateNewElementDimensions = (
    position: ResizeHandlePosition,
    startDimensions: ResizeDimensions,
    adjustedDelta: { x: number; y: number },
): ResizeDimensions => {
    const { width: startWidth, height: startHeight } = startDimensions;
    const { x: adjustedDeltaX, y: adjustedDeltaY } = adjustedDelta;

    let newWidth = startWidth;
    let newHeight = startHeight;

    // Handle width changes
    if (position.includes('left')) {
        newWidth = Math.round(Math.max(startWidth - adjustedDeltaX, 0));
    } else if (position.includes('right')) {
        newWidth = Math.round(Math.max(startWidth + adjustedDeltaX, 0));
    }

    // Handle height changes
    if (position.includes('top')) {
        newHeight = Math.round(Math.max(startHeight - adjustedDeltaY, 0));
    } else if (position.includes('bottom')) {
        newHeight = Math.round(Math.max(startHeight + adjustedDeltaY, 0));
    }

    return { width: newWidth, height: newHeight };
};

const calculateNewOverlayDimensions = (
    position: ResizeHandlePosition,
    startDimensions: ResizeDimensions,
    adjustedDelta: { x: number; y: number },
): ResizeDimensions => {
    const { width: startWidth, height: startHeight } = startDimensions;
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/rect/resize.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
