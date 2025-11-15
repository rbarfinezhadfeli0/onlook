# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/text/index.ts`
- **Type**: TypeScript
- **Size**: 7695 bytes
- **Lines**: 224

## Source Preview

```ts
import type { IFrameView } from '@/app/project/[id]/_components/canvas/frame/view';
import type { DomElement, EditTextResult, ElementPosition } from '@onlook/models';
import { makeAutoObservable } from 'mobx';
import type { EditorEngine } from '../engine';
import { adaptRectToCanvas } from '../overlay/utils';

export class TextEditingManager {
    private targetDomEl: DomElement | null = null;
    private originalContent: string | null = null;
    private shouldNotStartEditing = false;

    constructor(private editorEngine: EditorEngine) {
        makeAutoObservable(this);
    }

    get isEditing(): boolean {
        return this.targetDomEl !== null;
    }

    get targetElement(): DomElement | null {
        return this.targetDomEl;
    }

    async start(el: DomElement, frameView: IFrameView): Promise<void> {
        try {
            const isEditable = (await frameView.isChildTextEditable(el.oid ?? '')) as
                | boolean
                | null;
            if (isEditable !== true) {
                throw new Error(
                    isEditable === null
                        ? "Can't determine if text is editable"
                        : "Can't edit text because it's not plain text. Edit in code or use AI.",
                );
            }

            const res = (await frameView.startEditingText(el.domId)) as EditTextResult | null;
            if (!res) {
                throw new Error('Failed to start editing text, no result returned');
            }

            const computedStyles = (await frameView.getComputedStyleByDomId(el.domId)) as Record<
                string,
                string
            > | null;
            if (!computedStyles) {
                throw new Error('Failed to get computed styles for text editing');
            }

            const { originalContent } = res;
            this.targetDomEl = el;
            this.originalContent = originalContent;
            this.shouldNotStartEditing = true;
            this.editorEngine.history.startTransaction();

            const adjustedRect = adaptRectToCanvas(el.rect, frameView);
            const isComponent = el.instanceId !== null;
            this.editorEngine.overlay.clearUI();

            this.editorEngine.overlay.state.addTextEditor(
                adjustedRect,
                this.originalContent,
                el.styles?.computed ?? {},
                (content: string) => {
                    this.edit(content);
                },
                () => {
                    this.end();
                },
                isComponent,
            );
        } catch (error) {
            console.error('Error starting text edit:', error);
        }
    }

    async edit(newContent: string): Promise<void> {
        try {
            if (!this.targetDomEl) {
                throw new Error('No target dom element to edit');
            }
            const frameData = this.editorEngine.frames.get(this.targetDomEl.frameId);
            if (!frameData?.view) {
                throw new Error('No frameView found for text editing');
            }

            const res = await frameData.view.editText(
                this.targetDomEl.domId,
                newContent,
            );
            if (!res) {
                throw new Error('Failed to edit text. No dom element returned');
            }

            await this.handleEditedText(res.domEl, newContent, frameData.view);
        } catch (error) {
            console.error('Error editing text:', error);
        }
    }
```

## Overview

File located at `apps/web/client/src/components/store/editor/text/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
