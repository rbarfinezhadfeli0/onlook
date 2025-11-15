# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/group/index.ts`
- **Type**: TypeScript
- **Size**: 6033 bytes
- **Lines**: 214

## Source Preview

```ts
import type { DomElement } from '@onlook/models';
import type {
    ActionTarget,
    GroupContainer,
    GroupElementsAction,
    UngroupElementsAction
} from '@onlook/models/actions';
import { createDomId, createOid } from '@onlook/utility';
import type { EditorEngine } from '../engine';

export class GroupManager {
    constructor(private editorEngine: EditorEngine) { }

    async groupSelectedElements() {
        const selectedEls = this.editorEngine.elements.selected;
        const groupTarget = this.getGroupParentId(selectedEls);
        if (!groupTarget) {
            console.error('Failed to get group target');
            return;
        }
        const { frameId, parentDomId } = groupTarget;
        const groupAction = await this.getGroupAction(frameId, parentDomId, selectedEls);

        if (!groupAction) {
            console.error('Failed to get group action');
            return;
        }

        await this.editorEngine.action.run(groupAction);
    }

    async ungroupSelectedElement() {
        if (!this.canUngroupElement()) {
            console.error('Cannot ungroup elements');
            return;
        }

        const selectedEl = this.editorEngine.elements.selected[0];
        if (!selectedEl) {
            console.error('No selected element');
            return;
        }

        const ungroupAction = await this.getUngroupAction(selectedEl);
        if (!ungroupAction) {
            console.error('Failed to get ungroup action');
            return;
        }

        await this.editorEngine.action.run(ungroupAction);
    }

    getGroupParentId(
        elements: DomElement[],
        log = true,
    ): { frameId: string; parentDomId: string } | null {
        if (elements.length === 0) {
            if (log) {
                console.error('No elements to group');
            }
            return null;
        }

        const frameId = elements[0]?.frameId;
        const sameFrame = elements.every((el) => el.frameId === frameId);

        if (!sameFrame) {
            if (log) {
                console.error('Selected elements are not in the same frame');
            }
            return null;
        }

        const parentDomId = elements[0]?.parent?.domId;
        if (!parentDomId) {
            if (log) {
                console.error('No parent found');
            }
            return null;
        }

        const sameParent = elements.every((el) => el.parent?.domId === parentDomId);
        if (!sameParent) {
            if (log) {
                console.error('Selected elements are not in the same parent');
            }
            return null;
        }


        if (!frameId) {
            if (log) {
                console.error('No frame id found');
            }
            return null;
        }

        return { frameId, parentDomId };
    }
```

## Overview

File located at `apps/web/client/src/components/store/editor/group/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
