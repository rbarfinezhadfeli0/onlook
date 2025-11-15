# Documentation: manager.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/frames/manager.ts`
- **Type**: TypeScript
- **Size**: 9755 bytes
- **Lines**: 325

## Source Preview

```ts
import type { IFrameView } from '@/app/project/[id]/_components/canvas/frame/view';
import { api } from '@/trpc/client';
import { toDbFrame, toDbPartialFrame } from '@onlook/db';
import { type Frame } from '@onlook/models';
import { calculateNonOverlappingPosition } from '@onlook/utility';
import { debounce } from 'lodash';
import { makeAutoObservable } from 'mobx';
import { v4 as uuid } from 'uuid';
import type { EditorEngine } from '../engine';
import { roundDimensions } from './dimension';
import { FrameNavigationManager } from './navigation';

export interface FrameData {
    frame: Frame;
    view: IFrameView | null;
    selected: boolean;
}

export class FramesManager {
    private _frameIdToData = new Map<string, FrameData>();
    private _navigation = new FrameNavigationManager();
    private _disposers: Array<() => void> = [];

    constructor(private editorEngine: EditorEngine) {
        makeAutoObservable(this);
    }

    private updateFrameSelection(id: string, selected: boolean): void {
        const data = this._frameIdToData.get(id);
        if (data) {
            data.selected = selected;
            this._frameIdToData.set(id, data);
        }
    }

    applyFrames(frames: Frame[]) {
        frames.forEach((frame, index) => {
            this._frameIdToData.set(frame.id, {
                frame,
                view: null,
                // Select the first frame
                selected: index === 0
            });
        });
    }

    get selected(): FrameData[] {
        return Array.from(this._frameIdToData.values()).filter((w) => w.selected);
    }

    get navigation(): FrameNavigationManager {
        return this._navigation;
    }

    getAll(): FrameData[] {
        return Array.from(this._frameIdToData.values());
    }

    getByBranchId(branchId: string): FrameData[] {
        return Array.from(this._frameIdToData.values()).filter((w) => w.frame.branchId === branchId);
    }

    get(id: string): FrameData | null {
        return this._frameIdToData.get(id) ?? null;
    }

    registerView(frame: Frame, view: IFrameView) {
        const isSelected = this.isSelected(frame.id);
        this._frameIdToData.set(frame.id, { frame, view, selected: isSelected });
        const framePathname = new URL(view.src).pathname;
        this._navigation.registerFrame(frame.id, framePathname);
    }

    deregister(frame: Frame) {
        this._frameIdToData.delete(frame.id);
    }

    deregisterAll() {
        this._frameIdToData.clear();
    }

    isSelected(id: string) {
        return this._frameIdToData.get(id)?.selected ?? false;
    }

    select(frames: Frame[], multiselect = false) {
        if (!multiselect) {
            this.deselectAll();
            for (const frame of frames) {
                this.updateFrameSelection(frame.id, true);
            }
        } else {
            for (const frame of frames) {
                this.updateFrameSelection(frame.id, !this.isSelected(frame.id));
            }
        }
        this.notify();
    }

    deselect(frame: Frame) {
```

## Overview

File located at `apps/web/client/src/components/store/editor/frames/manager.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
