# Documentation: helpers.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/history/helpers.ts`
- **Type**: TypeScript
- **Size**: 9935 bytes
- **Lines**: 302

## Source Preview

```ts
import { EditorAttributes } from '@onlook/constants';
import type {
    Action,
    ActionElement,
    Change,
    GroupElementsAction,
    IndexActionLocation,
    InsertElementAction,
    RemoveElementAction,
    UngroupElementsAction,
    UpdateStyleAction,
    WriteCodeAction,
} from '@onlook/models/actions';
import { assertNever, createDomId, createOid } from '@onlook/utility';

export function reverse<T>(change: Change<T>): Change<T> {
    return { updated: change.original, original: change.updated };
}

export function reverseMoveLocation(location: IndexActionLocation): IndexActionLocation {
    return {
        ...location,
        index: location.originalIndex,
        originalIndex: location.index,
    };
}

export function reverseStyleAction(action: UpdateStyleAction): UpdateStyleAction {
    return {
        ...action,
        targets: action.targets.map((target) => ({
            ...target,
            change: reverse(target.change),
        })),
    };
}

export function reverseWriteCodeAction(action: WriteCodeAction): WriteCodeAction {
    return {
        ...action,
        diffs: action.diffs.map((diff) => ({
            ...diff,
            original: diff.generated,
            generated: diff.original,
        })),
    };
}

export function undoAction(action: Action): Action {
    switch (action.type) {
        case 'update-style':
            return reverseStyleAction(action);
        case 'insert-element':
            const removeAction: RemoveElementAction = {
                type: 'remove-element',
                targets: action.targets ? [...action.targets] : [],
                location: {
                    ...action.location,
                },
                element: getCleanedElement(
                    action.element,
                    action.element.domId,
                    action.element.oid,
                ),
                editText: null,
                pasteParams: null,
                codeBlock: null,
            };
            return removeAction;
        case 'remove-element':
            const insertAction: InsertElementAction = {
                type: 'insert-element',
                targets: action.targets ? [...action.targets] : [],
                location: {
                    ...action.location,
                },
                element: getCleanedElement(
                    action.element,
                    action.element.domId,
                    action.element.oid,
                ),
                editText: action.editText,
                pasteParams: action.pasteParams ? { ...action.pasteParams } : null,
                codeBlock: action.codeBlock,
            };
            return insertAction;
        case 'move-element':
            return {
                ...action,
                location: reverseMoveLocation(action.location),
            };
        case 'edit-text':
            return {
                ...action,
                originalContent: action.newContent,
                newContent: action.originalContent,
            };
        case 'group-elements':
            const ungroupAction: UngroupElementsAction = {
                type: 'ungroup-elements',
```

## Overview

File located at `apps/web/client/src/components/store/editor/history/helpers.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
