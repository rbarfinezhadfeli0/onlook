# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/move/index.ts`
- **Type**: TypeScript
- **Size**: 10597 bytes
- **Lines**: 337

## Source Preview

```ts
import type { DomElement, ElementPosition } from '@onlook/models';
import type { MoveElementAction } from '@onlook/models/actions';
import { makeAutoObservable } from 'mobx';
import type React from 'react';
import type { EditorEngine } from '../engine';
import type { FrameData } from '../frames';

enum DragState {
    PREPARING = 'preparing',
    IN_PROGRESS = 'in_progress',
}

interface MoveManagerState {
    dragOrigin: ElementPosition;
    dragTarget: DomElement;
    originalIndex: number | null;
    dragState: DragState;
}

export class MoveManager {
    state: MoveManagerState | null = null;
    MIN_DRAG_DISTANCE = 10;
    MIN_DRAG_PREPARATION_TIME = 150;

    constructor(private editorEngine: EditorEngine) {
        makeAutoObservable(this);
    }

    get shouldDrag() {
        return this.state !== null && this.state.originalIndex !== null;
    }

    get isPreparing() {
        return this.state?.dragState === DragState.PREPARING;
    }

    get isDragInProgress() {
        return this.state?.dragState === DragState.IN_PROGRESS;
    }

    setDragState(dragState: DragState) {
        if (this.state) {
            this.state.dragState = dragState;
        }
    }

    private dragPreparationTimer: ReturnType<typeof setTimeout> | null = null;

    startDragPreparation(el: DomElement, pos: ElementPosition, frameData: FrameData) {
        if (this.dragPreparationTimer) {
            clearTimeout(this.dragPreparationTimer);
        }

        this.state = {
            dragOrigin: pos,
            dragTarget: el,
            originalIndex: null,
            dragState: DragState.PREPARING,
        };

        this.dragPreparationTimer = setTimeout(() => {
            void (async () => {
                if (this.isPreparing) {
                    await this.prepareDrag(el, frameData);
                }
                this.dragPreparationTimer = null;
            })();
        }, this.MIN_DRAG_PREPARATION_TIME);
    }

    cancelDragPreparation() {
        if (this.dragPreparationTimer) {
            clearTimeout(this.dragPreparationTimer);
            this.dragPreparationTimer = null;
        }
        if (this.state?.dragState === DragState.PREPARING) {
            this.clear();
        }
    }

    async prepareDrag(el: DomElement, frameData: FrameData) {
        if (!this.state || this.state.dragState !== DragState.PREPARING) {
            console.warn('Cannot prepare drag without preparation state');
            return;
        }

        if (!this.editorEngine.elements.selected.some((selected) => selected.domId === el.domId)) {
            console.warn('Element not selected, cannot start drag');
            this.clear();
            return;
        }

        const positionType = el.styles?.computed?.position;
        if (positionType === 'absolute') {
            console.warn('Absolute mode dragging is disabled');
            this.clear();
            return;
        }

        if (!frameData.view) {
```

## Overview

File located at `apps/web/client/src/components/store/editor/move/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
