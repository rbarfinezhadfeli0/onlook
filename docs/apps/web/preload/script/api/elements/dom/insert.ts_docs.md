# Documentation: insert.ts

## File Metadata
- **Path**: `apps/web/preload/script/api/elements/dom/insert.ts`
- **Type**: TypeScript
- **Size**: 6099 bytes
- **Lines**: 194

## Source Preview

```ts
import { EditorAttributes, INLINE_ONLY_CONTAINERS } from '@onlook/constants';
import type { DomElement, LayerNode } from '@onlook/models';
import type { ActionElement, ActionLocation } from '@onlook/models/actions';
import { assertNever, getHtmlElement } from '../../../helpers';
import { getInstanceId, getOid, getOrAssignDomId } from '../../../helpers/ids';
import { buildLayerTree } from '../../dom';
import { cssManager } from '../../style';
import { getDeepElement, getDomElement } from '../helpers';

function findClosestIndex(container: HTMLElement, y: number): number {
    const children = Array.from(container.children);

    if (children.length === 0) {
        return 0;
    }

    let closestIndex = 0;

    let minDistance = Infinity;

    children.forEach((child, index) => {
        const rect = child.getBoundingClientRect();

        const childMiddle = rect.top + rect.height / 2;

        const distance = Math.abs(y - childMiddle);

        if (distance < minDistance) {
            minDistance = distance;
            closestIndex = index;
        }
    });

    const closestRect = children[closestIndex]?.getBoundingClientRect();

    if (!closestRect) {
        return 0;
    }

    const closestMiddle = closestRect.top + closestRect.height / 2;

    return y > closestMiddle ? closestIndex + 1 : closestIndex;
}

export function getInsertLocation(x: number, y: number): ActionLocation | null {
    const targetEl = findNearestBlockLevelContainer(x, y);
    if (!targetEl) {
        return null;
    }
    const display = window.getComputedStyle(targetEl).display;
    const isStackOrGrid = display === 'flex' || display === 'grid';
    if (isStackOrGrid) {
        const index = findClosestIndex(targetEl, y);
        return {
            type: 'index',
            targetDomId: getOrAssignDomId(targetEl),
            targetOid: getInstanceId(targetEl) || getOid(targetEl) || null,
            index,
            originalIndex: index,
        };
    }
    return {
        type: 'append',
        targetDomId: getOrAssignDomId(targetEl),
        targetOid: getInstanceId(targetEl) || getOid(targetEl) || null,
    };
}

function findNearestBlockLevelContainer(x: number, y: number): HTMLElement | null {
    let targetEl = getDeepElement(x, y) as HTMLElement | null;
    if (!targetEl) {
        return null;
    }

    let inlineOnly = true;
    while (targetEl && inlineOnly) {
        inlineOnly = INLINE_ONLY_CONTAINERS.has(targetEl.tagName.toLowerCase());
        if (inlineOnly) {
            targetEl = targetEl.parentElement;
        }
    }
    return targetEl;
}

export function insertElement(
    element: ActionElement,
    location: ActionLocation,
): { domEl: DomElement, newMap: Map<string, LayerNode> | null } | undefined {
    const targetEl = getHtmlElement(location.targetDomId);
    if (!targetEl) {
        console.warn(`Target element not found: ${location.targetDomId}`);
        return;
    }
    const newEl = createElement(element);

    switch (location.type) {
        case 'append':
            targetEl.appendChild(newEl);
            break;
        case 'prepend':
```

## Overview

File located at `apps/web/preload/script/api/elements/dom/insert.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
