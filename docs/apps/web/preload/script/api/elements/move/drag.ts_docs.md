# Documentation: drag.ts

## File Metadata
- **Path**: `apps/web/preload/script/api/elements/move/drag.ts`
- **Type**: TypeScript
- **Size**: 6636 bytes
- **Lines**: 226

## Source Preview

```ts
import { EditorAttributes } from '@onlook/constants';
import type { DomElement, ElementPosition } from '@onlook/models';
import { getHtmlElement, isValidHtmlElement } from '../../../helpers';
import { getOrAssignDomId } from '../../../helpers/ids';
import { getDomElement, restoreElementStyle } from '../helpers';
import { getDisplayDirection } from './helpers';
import { createStub, getCurrentStubIndex, moveStub, removeStub } from './stub';

export function startDrag(domId: string): number | null {
    const el = getHtmlElement(domId);
    if (!el) {
        console.warn(`Start drag element not found: ${domId}`);
        return null;
    }
    const parent = el.parentElement;
    if (!parent) {
        console.warn('Start drag parent not found');
        return null;
    }
    const htmlChildren = Array.from(parent.children).filter(isValidHtmlElement);
    const originalIndex = htmlChildren.indexOf(el);
    const styles = window.getComputedStyle(el);

    prepareElementForDragging(el);

    if (styles.position !== 'absolute') {
        createStub(el);
    }
    const pos = getAbsolutePosition(el);
    const rect = el.getBoundingClientRect();

    const offset = styles.position === 'absolute' ? {
        x: pos.left,
        y: pos.top
    } : {
        x: pos.left - rect.left,
        y: pos.top - rect.top
    };

    el.setAttribute(
        EditorAttributes.DATA_ONLOOK_DRAG_START_POSITION,
        JSON.stringify({ ...pos, offset }),
    );
    return originalIndex;
}

export function dragAbsolute(domId: string, x: number, y: number, origin: ElementPosition) {
    const el = getHtmlElement(domId);
    if (!el) {
        console.warn('Dragging element not found');
        return;
    }

    const parent = el.parentElement;
    if (parent) {
        const pos = JSON.parse(
            el.getAttribute(EditorAttributes.DATA_ONLOOK_DRAG_START_POSITION) || '{}',
        );

        const parentRect = parent.getBoundingClientRect();
        const newLeft = x - parentRect.left - (origin.x - pos.offset.x);
        const newTop = y - parentRect.top - (origin.y - pos.offset.y);
        el.style.left = `${newLeft}px`;
        el.style.top = `${newTop}px`;
    }
    el.style.transform = 'none';
}

export function drag(domId: string, dx: number, dy: number, x: number, y: number) {
    const el = getHtmlElement(domId);
    if (!el) {
        console.warn('Dragging element not found');
        return;
    }
    if (!el.style.transition) {
        el.style.transition = 'transform 0.05s cubic-bezier(0.2, 0, 0, 1)';
    }

    const pos = JSON.parse(
        el.getAttribute(EditorAttributes.DATA_ONLOOK_DRAG_START_POSITION) || '{}',
    );

    if (el.style.position !== 'fixed') {
        const styles = window.getComputedStyle(el);
        el.style.position = 'fixed';
        el.style.width = styles.width;
        el.style.height = styles.height;
        el.style.left = `${pos.left}px`;
        el.style.top = `${pos.top}px`;
    }

    el.style.transform = `translate(${dx}px, ${dy}px)`;

    const parent = el.parentElement;
    if (parent) {
        moveStub(el, x, y);
    }
}

export function endDragAbsolute(domId: string): {
```

## Overview

File located at `apps/web/preload/script/api/elements/move/drag.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
