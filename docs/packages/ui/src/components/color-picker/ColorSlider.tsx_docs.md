# Documentation: ColorSlider.tsx

## File Metadata
- **Path**: `packages/ui/src/components/color-picker/ColorSlider.tsx`
- **Type**: TypeScript
- **Size**: 4851 bytes
- **Lines**: 179

## Source Preview

```tsx
import { clamp } from 'lodash';
import type React from 'react';
import styled from '@emotion/styled';
import { usePointerStroke } from '../../hooks/use-pointer-stroke';
import { checkPattern } from './checkPattern';

export const ColorHandle = styled.div`
    border-radius: 50%;
    background: white;
    box-shadow: 0 1px 8px rgba(0, 0, 0, 0.2);
    display: grid;
    place-items: center;
    pointer-events: none;
    &::before {
        content: '';
        background-color: currentColor;
        width: 50%;
        height: 50%;
        border-radius: 50%;
    }
`;

const ColorSliderWrap = styled.div`
    display: grid;
    place-items: center;
    position: relative;
    z-index: 0; /* Create stacking context */
`;
const ColorSliderBar = styled.div`
    position: relative;
    overflow: hidden;
    cursor: pointer;
    &::before {
        content: '';

        z-index: -1;

        position: absolute;
        left: 0;
        right: 0;
        top: 0;
        bottom: 0;

        ${checkPattern('white', '#aaa', '8px')}
    }
`;
const ColorSliderGradient = styled.div`
    z-index: -1;
    position: absolute;
    left: 0;
    right: 0;
    top: 0;
    bottom: 0;
`;

export function createGradient(
    direction: 'right' | 'top',
    length: number,
    handleSize: number,
    colors: [string, number][],
): string {
    const offset = handleSize / 2 / length;
    const gradientLength = (length - handleSize) / length;

    const stops = colors.map(
        ([color, pos]) => `${color} ${(pos * gradientLength + offset) * 100}%`,
    );

    return `linear-gradient(${direction === 'right' ? 'to right' : 'to top'}, ${stops.join(',')})`;
}

export const ColorSlider: React.FC<{
    direction: 'right' | 'top';
    length: number;
    handleSize: number;
    railWidth: number;
    value: number;
    color: string;
    colorStops: string[];
    onChangeEnd?: (value: number) => void;
    onChange?: (value: number) => void;
    onMouseDown?: (value: number) => void;
}> = ({
    direction,
    length,
    handleSize,
    railWidth,
    color,
    colorStops,
    value,
    onChangeEnd,
    onChange,
    onMouseDown,
}) => {
    const gradient = createGradient(
        direction,
        length,
        handleSize,
        colorStops.map((stop, i) => [stop, i / (colorStops.length - 1)]),
    );
```

## Overview

File located at `packages/ui/src/components/color-picker/ColorSlider.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
