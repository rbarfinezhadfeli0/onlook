# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/insert/index.ts`
- **Type**: TypeScript
- **Size**: 16269 bytes
- **Lines**: 509

## Source Preview

```ts
import type { IFrameView } from '@/app/project/[id]/_components/canvas/frame/view';
import { DefaultSettings, EditorAttributes } from '@onlook/constants';
import type {
    DomElement,
    DropElementProperties,
    ElementPosition,
    ImageContentData,
    RectDimensions,
} from '@onlook/models';
import { EditorMode, InsertMode } from '@onlook/models';
import {
    type ActionElement,
    type ActionLocation,
    type ActionTarget,
    type InsertElementAction,
    type RemoveElementAction,
    type UpdateStyleAction,
} from '@onlook/models/actions';
import { StyleChangeType } from '@onlook/models/style';
import { colors } from '@onlook/ui/tokens';
import { canHaveBackgroundImage, createDomId, createOid, urlToRelativePath } from '@onlook/utility';
import type React from 'react';
import type { EditorEngine } from '../engine';
import type { FrameData } from '../frames';
import { getRelativeMousePositionToFrameView } from '../overlay/utils';

export class InsertManager {
    isDrawing = false;
    private drawOrigin: ElementPosition | undefined;

    constructor(private editorEngine: EditorEngine) { }

    getDefaultProperties(mode: InsertMode): DropElementProperties {
        switch (mode) {
            case InsertMode.INSERT_TEXT:
                return {
                    tagName: 'p',
                    styles: {
                        fontSize: '20px',
                        lineHeight: '24px',
                        color: '#000000',
                    },
                    textContent: null,
                };
            case InsertMode.INSERT_DIV:
                return {
                    tagName: 'div',
                    styles: {
                        width: '100px',
                        height: '100px',
                        backgroundColor: colors.blue[100],
                    },
                    textContent: null,
                };
            default:
                throw new Error(`No element properties defined for mode: ${mode}`);
        }
    }

    start(e: React.MouseEvent<HTMLDivElement>) {
        this.isDrawing = true;
        this.drawOrigin = {
            x: e.clientX,
            y: e.clientY,
        };
        this.updateInsertRect(this.drawOrigin);
    }

    draw(e: React.MouseEvent<HTMLDivElement>) {
        if (!this.isDrawing || !this.drawOrigin) {
            return;
        }
        const currentPos = {
            x: e.clientX,
            y: e.clientY,
        };
        this.updateInsertRect(currentPos);
    }

    async end(e: React.MouseEvent<HTMLDivElement>, frameView: IFrameView | null) {
        if (!this.isDrawing || !this.drawOrigin) {
            return null;
        }

        this.isDrawing = false;
        this.editorEngine.overlay.state.updateInsertRect(null);

        if (!frameView) {
            console.error('frameView not found');
            return;
        }
        const currentPos = { x: e.clientX, y: e.clientY };
        const newRect = this.getDrawRect(currentPos);

        const origin = getRelativeMousePositionToFrameView(e, frameView);
        await this.insertElement(frameView, newRect, origin);
        this.drawOrigin = undefined;
        this.editorEngine.state.editorMode = EditorMode.DESIGN;
    }
```

## Overview

File located at `apps/web/client/src/components/store/editor/insert/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
