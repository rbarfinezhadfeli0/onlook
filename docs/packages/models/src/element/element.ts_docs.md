# Documentation: element.ts

## File Metadata
- **Path**: `packages/models/src/element/element.ts`
- **Type**: TypeScript
- **Size**: 867 bytes
- **Lines**: 39

## Source Preview

```ts
interface BaseDomElement {
    domId: string;
    frameId: string;
    branchId: string;
    oid: string | null;
    instanceId: string | null;
    rect: DOMRect;
}

export interface ParentDomElement extends BaseDomElement {}

export interface DomElement extends BaseDomElement {
    tagName: string;
    styles: DomElementStyles | null;
    parent: ParentDomElement | null;
}

export interface DomElementStyles {
    defined: Record<string, string>; // Styles from stylesheets or inline
    computed: Record<string, string>; // Browser computed styles
}

export interface ElementPosition {
    x: number;
    y: number;
}

export interface DropElementProperties {
    tagName: string;
    styles: Record<string, string>;
    textContent: string | null;
}

export interface RectDimensions {
    width: number;
    height: number;
    top: number;
    left: number;
}
```

## Overview

File located at `packages/models/src/element/element.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
