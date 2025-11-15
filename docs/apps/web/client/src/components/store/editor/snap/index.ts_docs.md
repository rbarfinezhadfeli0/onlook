# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/snap/index.ts`
- **Type**: TypeScript
- **Size**: 7978 bytes
- **Lines**: 239

## Source Preview

```ts
import type { RectDimension, RectPosition } from '@onlook/models';
import { makeAutoObservable } from 'mobx';
import type { EditorEngine } from '../engine';
import type { SnapBounds, SnapConfig, SnapFrame, SnapLine, SnapTarget } from './types';
import { SnapLineType } from './types';

const SNAP_CONFIG = {
    DEFAULT_THRESHOLD: 12,
    LINE_EXTENSION: 160,
} as const;

export class SnapManager {
    config: SnapConfig = {
        threshold: SNAP_CONFIG.DEFAULT_THRESHOLD,
        enabled: true,
        showGuidelines: true,
    };

    activeSnapLines: SnapLine[] = [];

    constructor(private editorEngine: EditorEngine) {
        makeAutoObservable(this);
    }

    private createSnapBounds(position: RectPosition, dimension: RectDimension): SnapBounds {
        const left = position.x;
        const top = position.y;
        const right = position.x + dimension.width;
        const bottom = position.y + dimension.height;
        const centerX = position.x + dimension.width / 2;
        const centerY = position.y + dimension.height / 2;

        return {
            left,
            top,
            right,
            bottom,
            centerX,
            centerY,
            width: dimension.width,
            height: dimension.height,
        };
    }

    private getSnapFrames(excludeFrameId?: string): SnapFrame[] {
        return this.editorEngine.frames.getAll()
            .filter(frameData => frameData.frame.id !== excludeFrameId)
            .map(frameData => {
                const frame = frameData.frame;
                return {
                    id: frame.id,
                    position: frame.position,
                    dimension: frame.dimension,
                    bounds: this.createSnapBounds(frame.position, frame.dimension),
                };
            });
    }

    calculateSnapTarget(
        dragFrameId: string,
        currentPosition: RectPosition,
        dimension: RectDimension,
    ): SnapTarget | null {
        if (!this.config.enabled) {
            return null;
        }

        const dragBounds = this.createSnapBounds(currentPosition, dimension);
        const otherFrames = this.getSnapFrames(dragFrameId);
        
        if (otherFrames.length === 0) {
            return null;
        }

        const snapCandidates: Array<{ position: RectPosition; lines: SnapLine[]; distance: number }> = [];

        for (const otherFrame of otherFrames) {
            const candidates = this.calculateSnapCandidates(dragBounds, otherFrame);
            snapCandidates.push(...candidates);
        }

        if (snapCandidates.length === 0) {
            return null;
        }

        snapCandidates.sort((a, b) => a.distance - b.distance);
        const bestCandidate = snapCandidates[0];

        if (!bestCandidate || bestCandidate.distance > this.config.threshold) {
            return null;
        }

        const firstLine = bestCandidate.lines[0];
        if (!firstLine) {
            return null;
        }

        return {
            position: bestCandidate.position,
            snapLines: [firstLine],
```

## Overview

File located at `apps/web/client/src/components/store/editor/snap/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
