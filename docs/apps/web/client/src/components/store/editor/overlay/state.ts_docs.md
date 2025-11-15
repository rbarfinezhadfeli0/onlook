# Documentation: state.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/overlay/state.ts`
- **Type**: TypeScript
- **Size**: 4816 bytes
- **Lines**: 175

## Source Preview

```ts
import type { DomElementStyles, RectDimensions } from '@onlook/models';
import { makeAutoObservable } from 'mobx';
import { nanoid } from 'nanoid/non-secure';

export interface MeasurementState {
    fromRect: RectDimensions;
    toRect: RectDimensions;
}

export interface ClickRectState extends RectDimensions {
    isComponent?: boolean;
    styles: DomElementStyles | null;
    id: string;
}

export interface TextEditorState {
    rect: RectDimensions;
    content: string;
    styles: Record<string, string>;
    isComponent?: boolean;
    onChange?: (content: string) => void;
    onStop?: () => void;
}

export interface HoverRectState {
    rect: RectDimensions;
    isComponent?: boolean;
}

export interface DragElementState {
    rect: RectDimensions;
    styles: Record<string, string>;
    isComponent?: boolean;
    id: string;
}
export class OverlayState {
    clickRects: ClickRectState[] = [];
    insertRect: RectDimensions | null = null;
    textEditor: TextEditorState | null = null;
    hoverRect: HoverRectState | null = null;
    measurement: MeasurementState | null = null;

    constructor() {
        makeAutoObservable(this);
    }

    updateHoverRect = (rect: RectDimensions | null, isComponent?: boolean) => {
        this.hoverRect = rect ? { rect, isComponent } : null;
    };

    removeHoverRect = () => {
        this.hoverRect = null;
    };

    updateInsertRect = (rect: RectDimensions | null) => {
        this.insertRect = rect;
    };

    addClickRect = (
        rect: RectDimensions,
        styles: DomElementStyles | null,
        isComponent?: boolean,
        domId?: string,
    ) => {
        this.clickRects = [
            ...this.clickRects,
            {
                ...rect,
                styles,
                isComponent,
                id: domId ?? nanoid(4),
            },
        ];
    };

    updateClickedRects = (newRect: Partial<RectDimensions>) => {
        this.clickRects = this.clickRects.map((rect) => ({
            ...rect,
            ...newRect,
        }));
    };

    updateClickRectStyles = (
        id: string,
        styles: DomElementStyles | null,
        rect?: RectDimensions,
    ) => {
        this.clickRects = this.clickRects.map((clickRect) => {
            if (clickRect.id === id) {
                return {
                    ...clickRect,
                    ...(rect ?? {}),
                    styles: {
                        defined: {
                            ...clickRect.styles?.defined,
                            ...styles?.defined,
                        },
                        computed: {
                            ...clickRect.styles?.computed,
                            ...styles?.computed,
```

## Overview

File located at `apps/web/client/src/components/store/editor/overlay/state.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
