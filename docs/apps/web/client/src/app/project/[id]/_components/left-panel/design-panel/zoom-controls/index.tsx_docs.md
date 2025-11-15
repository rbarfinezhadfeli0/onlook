# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/zoom-controls/index.tsx`
- **Type**: TypeScript
- **Size**: 7235 bytes
- **Lines**: 189

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { transKeys } from '@/i18n/keys';
import { Input } from '@onlook/ui/input';
import { Popover, PopoverContent, PopoverTrigger } from '@onlook/ui/popover';
import { Tooltip, TooltipContent, TooltipPortal, TooltipTrigger } from '@onlook/ui/tooltip';
import { observer } from 'mobx-react-lite';
import { useEffect, useState } from 'react';

import { Hotkey } from '@/components/hotkey';
import { EditorAttributes } from '@onlook/constants';
import { HotkeyLabel } from '@onlook/ui/hotkey-label';
import { useTranslations } from 'next-intl';

export const ZoomControls = observer(() => {
    const editorEngine = useEditorEngine();
    const scale = editorEngine.canvas.scale;
    const t = useTranslations();

    const [inputValue, setInputValue] = useState(`${Math.round(scale * 100)}%`);
    const [isDropdownOpen, setIsDropdownOpen] = useState(false);

    useEffect(() => {
        setInputValue(`${Math.round(scale * 100)}%`);
    }, [editorEngine.canvas.scale]);

    const ZOOM_SENSITIVITY = 0.5;
    const MIN_ZOOM = 0.1;
    const MAX_ZOOM = 3;

    const handleZoom = (factor: number) => {
        const container = document.getElementById(EditorAttributes.CANVAS_CONTAINER_ID);
        if (container == null) {
            return;
        }

        const zoomFactor = factor * ZOOM_SENSITIVITY;
        const newScale = scale * (1 + zoomFactor);
        const lintedScale = clampZoom(newScale);
        editorEngine.canvas.scale = lintedScale;
    };

    function clampZoom(scale: number) {
        return Math.min(Math.max(scale, MIN_ZOOM), MAX_ZOOM);
    }

    const handleZoomToFit = () => {
        const container = document.getElementById(EditorAttributes.CANVAS_CONTAINER_ID);
        if (!container) {
            console.warn('No container found');
            return;
        }

        const viewport = container.parentElement;
        if (!viewport) {
            console.warn('No viewport found');
            return;
        }

        const iframe = container.querySelector('iframe');
        if (!iframe) {
            console.warn('No iframe found');
            return;
        }

        const iframeStyle = window.getComputedStyle(iframe);
        const contentWidth = parseInt(iframeStyle.width, 10) || iframe.offsetWidth;
        const contentHeight = parseInt(iframeStyle.height, 10) || iframe.offsetHeight;

        const viewportRect = viewport.getBoundingClientRect();
        const availableWidth = viewportRect.width;
        const availableHeight = viewportRect.height;

        if (
            contentWidth <= 0 ||
            contentHeight <= 0 ||
            availableWidth <= 0 ||
            availableHeight <= 0
        ) {
            console.warn('Invalid dimensions');
            return;
        }

        const scaleX = availableWidth / contentWidth;
        const scaleY = availableHeight / contentHeight;
        const newScale = Math.min(scaleX, scaleY) * 0.9;

        if (!isFinite(newScale) || newScale <= 0) {
            console.warn('Invalid scale');
            return;
        }

        editorEngine.canvas.scale = newScale;

        const scaledWidth = contentWidth * newScale;
        const scaledHeight = contentHeight * newScale;

        const newPosition = {
            x: (availableWidth - scaledWidth) / 2,
            y: (availableHeight - scaledHeight) / 2,
        };
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/zoom-controls/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
