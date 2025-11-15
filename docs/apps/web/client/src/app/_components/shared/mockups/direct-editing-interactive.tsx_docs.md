# Documentation: direct-editing-interactive.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/shared/mockups/direct-editing-interactive.tsx`
- **Type**: TypeScript
- **Size**: 21834 bytes
- **Lines**: 476

## Source Preview

```tsx
import React, { useState, useEffect } from 'react';
import { Icons } from '@onlook/ui/icons';
import { Illustrations } from '../../landing-page/illustrations';

function DraggableElement({
    elementId,
    selectedElement,
    setSelectedElement,
    draggedElement,
    setDraggedElement,
    dragOffset,
    setDragOffset,
    children,
    style = {},
    outlineColor = 'red',
    initialSize = { width: 100, height: 100 },
    ...rest
}: {
    elementId: string,
    selectedElement: string | null,
    setSelectedElement: (id: string) => void,
    draggedElement: string | null,
    setDraggedElement: (id: string | null) => void,
    dragOffset: { x: number, y: number },
    setDragOffset: (offset: { x: number, y: number }) => void,
    children: React.ReactNode,
    style?: React.CSSProperties,
    outlineColor?: string,
    initialSize?: { width: number, height: number },
    [key: string]: any
}) {
    const isSelected = selectedElement === elementId;
    const [size, setSize] = React.useState<{ width: number; height: number }>({ 
        width: initialSize.width, 
        height: initialSize.height 
    });
    const [isResizing, setIsResizing] = React.useState(false);
    type Corner = 'top-left' | 'top-right' | 'bottom-left' | 'bottom-right';
    type ResizeOrigin = {
        mouseX: number;
        mouseY: number;
        width: number;
        height: number;
        left: number;
        top: number;
        corner: Corner;
    } | null;
    const [resizeOrigin, setResizeOrigin] = React.useState<ResizeOrigin>(null);
    const elementRef = React.useRef<HTMLDivElement>(null);
    const aspectRatioRef = React.useRef(1);

    React.useEffect(() => {
        if (elementRef.current) {
            aspectRatioRef.current = initialSize.width / initialSize.height;
        }
    }, [initialSize.width, initialSize.height]);

    const handleResizeMouseDown = (corner: Corner) => (e: React.MouseEvent<HTMLDivElement>) => {
        e.stopPropagation();
        e.preventDefault();
        if (!elementRef.current) return;
        const rect = elementRef.current.getBoundingClientRect();
        setIsResizing(true);
        setResizeOrigin({
            mouseX: e.clientX,
            mouseY: e.clientY,
            width: rect.width,
            height: rect.height,
            left: rect.left,
            top: rect.top,
            corner,
        });
        document.body.style.cursor =
            corner === 'top-left' || corner === 'bottom-right' ? 'nwse-resize' : 'nesw-resize';
    };

    React.useEffect(() => {
        if (!isResizing || !resizeOrigin) return;
        const handleMouseMove = (e: MouseEvent) => {
            const dx = e.clientX - resizeOrigin.mouseX;
            const dy = e.clientY - resizeOrigin.mouseY;
            let scaleDelta;
            if (
                resizeOrigin.corner === 'top-left' || resizeOrigin.corner === 'bottom-right'
            ) {
                scaleDelta = Math.max(dx, dy);
            } else {
                scaleDelta = Math.max(-dx, dy);
            }
            let newWidth = Math.max(24, resizeOrigin.width + scaleDelta);
            let newHeight = Math.max(24, newWidth / aspectRatioRef.current);
            setSize({ width: newWidth, height: newHeight });
        };
        const handleMouseUp = () => {
            setIsResizing(false);
            setResizeOrigin(null);
            document.body.style.cursor = '';
        };
        document.addEventListener('mousemove', handleMouseMove);
        document.addEventListener('mouseup', handleMouseUp);
```

## Overview

File located at `apps/web/client/src/app/_components/shared/mockups/direct-editing-interactive.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
