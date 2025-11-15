# index.ts

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/components/store/editor/frame-events/index.ts`
- **Extension**: .ts
- **Size**: 5,557 characters, 452 words, 159 lines
- **Language**: typescript

## Original Source

```typescript
'use client';

import type { Frame, LayerNode } from '@onlook/models';
import { debounce } from 'lodash';
import { makeAutoObservable, reaction } from 'mobx';
import type { EditorEngine } from '../engine';

export class FrameEventManager {
    isCanvasOutOfView = false;
    private viewportReactionDisposer?: () => void;

    constructor(private editorEngine: EditorEngine) {
        makeAutoObservable(this);
    }

    init() {
        this.viewportReactionDisposer = reaction(
            () => ({
                position: this.editorEngine.canvas.position,
                scale: this.editorEngine.canvas.scale,
                frames: this.editorEngine.frames.getAll(),
            }),
            () => this.handleViewportCheck(),
            {
                fireImmediately: true,
            },
        );
    }

    private async undebouncedHandleWindowMutated() {
        try {
            await this.editorEngine.refreshLayers();
            await this.editorEngine.overlay.refresh();
            await this.validateAndCleanSelections();
        } catch (error) {
            console.error('Error handling window mutation:', error);
        }
    }

    handleWindowMutated = debounce(this.undebouncedHandleWindowMutated, 1000, {
        leading: true,
        trailing: true,
    });

    private isFrameInViewport(frame: Frame): boolean {
        const canvasPos = this.editorEngine.canvas.position;
        const canvasScale = this.editorEngine.canvas.scale;

        const screenX = canvasPos.x + frame.position.x * canvasScale;
        const screenY = canvasPos.y + frame.position.y * canvasScale;
        const screenWidth = frame.dimension.width * canvasScale;
        const screenHeight = frame.dimension.height * canvasScale;

        return !(
            screenX + screenWidth < 0 ||
            screenX > window.innerWidth ||
            screenY + screenHeight < 0 ||
            screenY > window.innerHeight
        );
    }

    private undebouncedViewportCheck = () => {
        if (typeof window === 'undefined') {
            this.isCanvasOutOfView = false;
            return;
        }

        const frames = this.editorEngine.frames.getAll();
        if (frames.length === 0) {
            this.isCanvasOutOfView = false;
            return;
        }

        const isAnyFrameInView = frames.some((frame) => this.isFrameInViewport(frame.frame));
        this.isCanvasOutOfView = !isAnyFrameInView;
    };

    handleViewportCheck = debounce(this.undebouncedViewportCheck, 500, {
        leading: true,
        trailing: true,
    });

    recenterCanvas = () => {
        const frames = this.editorEngine.frames.getAll();
        const firstFrame = frames[0]?.frame;

        if (firstFrame) {
            const canvasScale = this.editorEngine.canvas.scale;

            const frameCenterX = firstFrame.position.x + firstFrame.dimension.width / 2;
            const frameCenterY = firstFrame.position.y + firstFrame.dimension.height / 2;

            const defaultPosition = this.editorEngine.canvas.getDefaultPanPosition();
            const viewportCenterX = window.innerWidth / 2 - defaultPosition.x;
            const viewportCenterY = window.innerHeight / 2 - defaultPosition.y;

            this.editorEngine.canvas.position = {
                x: viewportCenterX - frameCenterX * canvasScale,
                y: viewportCenterY - frameCenterY * canvasScale,
            };
        } else {
            this.editorEngine.canvas.position = this.editorEngine.canvas.getDefaultPanPosition();
        }
    };

    async handleWindowResized(): Promise<void> {
        try {
            await this.editorEngine.overlay.refresh();
        } catch (error) {
            console.error('Error handling window resize:', error);
        }
    }

    async handleDomProcessed(frameId: string, data: { layerMap: Record<string, LayerNode>; rootNode: LayerNode }): Promise<void> {
        try {
            const layerMapConverted = new Map(Object.entries(data.layerMap));

            const frameData = this.editorEngine.frames.get(frameId);
            if (!frameData) {
                console.warn('Frame not found for DOM processing');
                return;
            }

            this.editorEngine.ast.setMapRoot(frameId, data.rootNode, layerMapConverted);
            await this.editorEngine.overlay.refresh();
        } catch (error) {
            console.error('Error handling DOM processed:', error);
        }
    }

    private async validateAndCleanSelections(): Promise<void> {
        const selectedElements = this.editorEngine.elements.selected;
        const stillValidElements = await Promise.all(
            selectedElements.map(async (el) => {
                const frameData = this.editorEngine.frames.get(el.frameId);
                if (!frameData?.view) {
                    console.error('No frame view found');
                    return null;
                }
                try {
                    const domEl = await frameData.view.getElementByDomId(el.domId, false);
                    return domEl ? el : null;
                } catch {
                    return null;
                }
            })
        );

        const validElements = stillValidElements.filter((el): el is typeof selectedElements[0] => el !== null);
        if (validElements.length !== selectedElements.length) {
            this.editorEngine.elements.click(validElements);
        }
    }

    clear() {
        this.viewportReactionDisposer?.();
        this.viewportReactionDisposer = undefined;
    }
} 
```

## High-Level Overview

This file is located at `apps/web/client/src/components/store/editor/frame-events/index.ts` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Classes

- `FrameEventManager`

### Dependencies/Imports

- `lodash`
- `mobx`

## Usage Examples

See the source code above for implementation details.

## Performance & Security Notes

- Review this file for any security-sensitive operations
- Check for proper input validation and error handling
- Ensure no hardcoded credentials or secrets

## Related Files

This file may interact with other files in the repository. See folder documentation for context.

## Tests

Check for corresponding test files in test directories.

---
*Documentation generated by Repo Book Generator v1.0.0*
