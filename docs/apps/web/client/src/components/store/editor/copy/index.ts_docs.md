# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/copy/index.ts`
- **Type**: TypeScript
- **Size**: 5387 bytes
- **Lines**: 182

## Source Preview

```ts
import type { DomElement } from '@onlook/models';
import type {
    ActionElement,
    ActionLocation,
    ActionTarget,
    InsertElementAction,
} from '@onlook/models/actions';
import { createDomId, createOid } from '@onlook/utility';
import { makeAutoObservable } from 'mobx';
import type { EditorEngine } from '../engine';
import { getCleanedElement } from '../history/helpers';

export class CopyManager {
    copied: {
        element: ActionElement;
        codeBlock: string | null;
    } | null = null;

    constructor(private editorEngine: EditorEngine) {
        makeAutoObservable(this);
    }

    async copy() {
        const selected = this.editorEngine.elements.selected;
        if (selected.length === 0) {
            return;
        }
        const selectedEl = this.editorEngine.elements.selected[0];
        if (!selectedEl) {
            console.error('Failed to copy element');
            return;
        }
        const frameId = selectedEl.frameId;
        const frameData = this.editorEngine.frames.get(frameId);
        if (!frameData) {
            console.error('Failed to get frameView');
            return;
        }

        if (!frameData.view) {
            console.error('No frame view found');
            return;
        }

        const targetEl: ActionElement | null = (await frameData.view.getActionElement(
            selectedEl.domId,
        ));

        if (!targetEl) {
            console.error('Failed to copy element');
            return;
        }
        if (!selectedEl.oid) {
            console.error('Failed to copy element');
            return;
        }

        const branchData = this.editorEngine.branches.getBranchDataById(selectedEl.branchId);
        if (!branchData) {
            console.error(`Branch data not found for branchId: ${selectedEl.branchId}`);
            return;
        }

        const metadata = await branchData.codeEditor.getJsxElementMetadata(selectedEl.oid);
        this.copied = { element: targetEl, codeBlock: metadata?.code || null };
        await this.clearClipboard();
    }

    async clearClipboard() {
        try {
            await navigator.clipboard.writeText('');
        } catch (error) {
            console.warn('Failed to clear clipboard:', error);
        }
    }

    async paste() {
        const selected = this.editorEngine.elements.selected;
        if (selected.length === 0) {
            return;
        }

        if (!this.copied) {
            console.warn('Nothing to paste');
            return;
        }

        const selectedEl = this.editorEngine.elements.selected[0];

        if (!selectedEl) {
            console.error('Failed to paste element');
            return;
        }

        const targets: Array<ActionTarget> = this.editorEngine.elements.selected.map(
            (selectedEl) => {
                const target: ActionTarget = {
                    frameId: selectedEl.frameId,
                    branchId: selectedEl.branchId,
                    domId: selectedEl.domId,
```

## Overview

File located at `apps/web/client/src/components/store/editor/copy/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
