# Documentation: measurement.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/measurement.tsx`
- **Type**: TypeScript
- **Size**: 19045 bytes
- **Lines**: 479

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { adaptRectToCanvas, adaptValueToCanvas } from '@/components/store/editor/overlay/utils';
import type { RectDimensions } from '@onlook/models';
import { colors } from '@onlook/ui/tokens';
import React, { memo, useMemo } from 'react';
import { BaseRect } from './rect/base';

interface Point {
    x: number;
    y: number;
}

interface Distance {
    value: number;
    start: Point;
    end: Point;
    supportLine?: {
        start: Point;
        end: Point;
    };
}

interface RectPoint extends RectDimensions {
    right: number;
    bottom: number;
}

interface MeasurementProps {
    fromRect: RectDimensions;
    toRect: RectDimensions;
}

const toRectPoint = (rect: RectDimensions): RectPoint => ({
    ...rect,
    right: rect.left + rect.width,
    bottom: rect.top + rect.height,
    width: rect.width,
    height: rect.height,
    left: rect.left,
    top: rect.top,
});

const isBetween = (x: number, start: number, end: number): boolean => {
    return (start <= x && x <= end) || (end <= x && x <= start);
};

const isIntersect = (rectA: RectPoint, rectB: RectPoint): boolean => {
    if (rectA.left > rectB.right || rectB.left > rectA.right) {
        return false;
    }
    if (rectA.top > rectB.bottom || rectB.top > rectA.bottom) {
        return false;
    }
    return true;
};

const getInsideRect = (rectA: RectPoint, rectB: RectPoint): RectPoint | null => {
    if (
        rectA.left >= rectB.left &&
        rectA.right <= rectB.right &&
        rectA.top >= rectB.top &&
        rectA.bottom <= rectB.bottom
    ) {
        return rectA;
    } else if (
        rectB.left >= rectA.left &&
        rectB.right <= rectA.right &&
        rectB.top >= rectA.top &&
        rectB.bottom <= rectA.bottom
    ) {
        return rectB;
    }
    return null;
};

export const MeasurementOverlay: React.FC<MeasurementProps> = memo(({ fromRect, toRect }) => {
    const editorEngine = useEditorEngine();
    const frameData = editorEngine.frames.get(editorEngine.elements.selected[0]?.frameId ?? '');
    const frameView = frameData?.view;

    const fromRectAdjusted = useMemo(
        () => (frameView ? adaptRectToCanvas(fromRect, frameView) : fromRect),
        [fromRect, frameView],
    );
    const toRectAdjusted = useMemo(
        () => (frameView ? adaptRectToCanvas(toRect, frameView) : toRect),
        [toRect, frameView],
    );

    const fromRectPoint = useMemo(() => toRectPoint(fromRect), [fromRect]);
    const toRectPointResult = useMemo(() => toRectPoint(toRect), [toRect]);

    type DistanceWithoutSupportLine = Omit<Distance, 'supportLine'>;

    const createDistance = (
        distance: DistanceWithoutSupportLine,
        toRect: RectPoint,
        isHorizontal: boolean,
    ): Distance => {
        const result: Distance = { ...distance };
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/measurement.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
