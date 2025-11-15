# Documentation: use-box-control.ts

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/hooks/use-box-control.ts`
- **Type**: TypeScript
- **Size**: 8136 bytes
- **Lines**: 237

## Source Preview

```ts
import { useEditorEngine } from '@/components/store/editor';
import { capitalizeFirstLetter, stringToParsedValue } from '@onlook/utility';
import type { CSSProperties } from 'react';
import { useCallback, useEffect, useMemo, useState } from 'react';

export type BoxType = 'margin' | 'padding' | 'border' | 'radius';
export type BoxSide = 'Top' | 'Right' | 'Bottom' | 'Left';
export type RadiusCorner = `${BoxSide}${BoxSide}Radius`;
export type BoxProperty =
    | BoxType
    | `${BoxType}${BoxSide}`
    | `border${RadiusCorner}`
    | `border${BoxSide}Width`
    | 'borderColor'
    | `border${BoxSide}Color`;

type CSSBoxProperty = keyof Pick<
    CSSProperties,
    | 'margin'
    | 'marginTop'
    | 'marginRight'
    | 'marginBottom'
    | 'marginLeft'
    | 'padding'
    | 'paddingTop'
    | 'paddingRight'
    | 'paddingBottom'
    | 'paddingLeft'
    | 'borderWidth'
    | 'borderTopWidth'
    | 'borderRightWidth'
    | 'borderBottomWidth'
    | 'borderLeftWidth'
    | 'borderColor'
    | 'borderTopColor'
    | 'borderRightColor'
    | 'borderBottomColor'
    | 'borderLeftColor'
    | 'borderRadius'
    | 'borderTopLeftRadius'
    | 'borderTopRightRadius'
    | 'borderBottomRightRadius'
    | 'borderBottomLeftRadius'
>;

interface BoxState {
    num: number | undefined;
    unit: string;
    value: string;
}

type BoxStateMap = Record<CSSBoxProperty, BoxState>;

const CORNERS_RADIUS: RadiusCorner[] = [
    'TopLeftRadius',
    'TopRightRadius',
    'BottomRightRadius',
    'BottomLeftRadius',
];

const SIDES: BoxSide[] = ['Top', 'Right', 'Bottom', 'Left'];

const createBoxState = (num?: number, unit: string = 'px'): BoxState => ({
    num,
    unit,
    value: num ? `${num}${unit}` : '--',
});

const createDefaultState = (type: BoxType): BoxStateMap => {
    const state = {} as BoxStateMap;

    if (type === 'radius') {
        state.borderRadius = createBoxState();
        CORNERS_RADIUS.forEach((corner) => {
            state[`border${corner}` as CSSBoxProperty] = createBoxState();
        });
    } else if (type === 'border') {
        state.borderWidth = createBoxState();
        SIDES.forEach((side) => {
            state[`border${side}Width` as CSSBoxProperty] = createBoxState();
            state[`border${side}Color` as CSSBoxProperty] = {
                num: undefined,
                unit: '',
                value: '#000000',
            };
        });
    } else {
        state[type] = createBoxState();
        SIDES.forEach((side) => {
            state[`${type}${side}` as CSSBoxProperty] = createBoxState();
        });
    }

    return state;
};

const hasBorderWidth = (borderState: BoxState | undefined): boolean => {
    if (!borderState) return false;

    if (borderState.unit === 'px') {
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/editor-bar/hooks/use-box-control.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
