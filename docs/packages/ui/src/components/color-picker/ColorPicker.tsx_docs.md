# Documentation: ColorPicker.tsx

## File Metadata
- **Path**: `packages/ui/src/components/color-picker/ColorPicker.tsx`
- **Type**: TypeScript
- **Size**: 14967 bytes
- **Lines**: 369

## Source Preview

```tsx
import styled from '@emotion/styled';
import { Color, mod } from '@onlook/utility';
import type React from 'react';
import { useCallback, useEffect, useState } from 'react';
import tw from 'tailwind-styled-components';
import { cn } from '../../utils';
import { DraftableInput } from '../draftable-input';
import { InputGroup } from '../input-group';
import { ColorSlider } from './ColorSlider';
import EyeDropperButton from './EyeDropperButton';
import { SVPicker } from './SVPicker';

const Input = tw(DraftableInput)`
  outline-0 w-full h-6 bg-background-onlook/70 rounded focus:ring-1 ring-inset ring-foreground-active text-foreground-primary placeholder:text-foreground-disabled text-center
`;

type SliderMode = 'hsl' | 'hsv' | 'rgb' | 'hex';

const InputsRow = ({
    color,
    onChangeEnd,
    onChange,
}: {
    color: Color;
    onChangeEnd?: (color: Color) => void;
    onChange?: (color: Color) => void;
}) => {
    const [mode, setMode] = useState<SliderMode>('hex');

    const rgbColor = color.rgb;
    const hslColor = color.hsl;

    return (
        <div className="z-50 grid grid-cols-[48px_1fr_1fr_1fr_46px] gap-1 text-mini">
            <div className="flex items-center justify-center gap-1 min-w-0 ">
                <label
                    className="text-small text-foreground-primary cursor-pointer hover:text-foreground-hover bg-background-secondary border-[0.5px] border-foreground-tertiary/50 hover:bg-background-hover w-full flex rounded-sm justify-center py-[0.5px] select-none"
                    onClick={() =>
                        mode === 'hsl'
                            ? setMode('hsv')
                            : mode === 'hsv'
                              ? setMode('rgb')
                              : mode === 'rgb'
                                ? setMode('hex')
                                : setMode('hsl')
                    }
                >
                    {mode.toUpperCase()}
                </label>
            </div>
            {mode === 'hsl' ? (
                <InputGroup className="grid grid-cols-subgrid col-span-3 gap-[1px]">
                    <Input
                        value={Math.round(hslColor['h'] * 100).toString()}
                        onChangeValue={(valueString) => {
                            const value = mod(Number.parseInt(valueString) / 100, 1);
                            const newColor = Color.hsl({
                                ...hslColor,
                                h: value,
                            });
                            onChangeEnd?.(newColor);
                            onChange?.(newColor);
                            return true;
                        }}
                    />
                    <Input
                        value={Math.round(hslColor['s'] * 100).toString()}
                        onChangeValue={(valueString) => {
                            const value = mod(Number.parseInt(valueString) / 100, 1);
                            const newColor = Color.hsl({
                                ...hslColor,
                                s: value,
                            });
                            onChangeEnd?.(newColor);
                            onChange?.(newColor);
                            return true;
                        }}
                    />
                    <Input
                        value={Math.round(hslColor['l'] * 100).toString()}
                        onChangeValue={(valueString) => {
                            const value = mod(Number.parseInt(valueString) / 100, 1);
                            const newColor = Color.hsl({
                                ...hslColor,
                                l: value,
                            });
                            onChangeEnd?.(newColor);
                            onChange?.(newColor);
                            return true;
                        }}
                    />
                </InputGroup>
            ) : mode === 'hsv' ? (
                <InputGroup className="grid grid-cols-subgrid col-span-3 gap-[1px]">
                    <Input
                        value={Math.round(color.h * 360).toString()}
                        onChangeValue={(hString) => {
                            const h = mod(Number.parseInt(hString) / 360, 1);
                            const newColor = new Color({ ...color, h });
                            onChangeEnd?.(newColor);
```

## Overview

File located at `packages/ui/src/components/color-picker/ColorPicker.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
