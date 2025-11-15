# Documentation: layers.ts

## File Metadata
- **Path**: `packages/models/src/element/layers.ts`
- **Type**: TypeScript
- **Size**: 573 bytes
- **Lines**: 25

## Source Preview

```ts
export enum DynamicType {
    ARRAY = 'array',
    CONDITIONAL = 'conditional',
    UNKNOWN = 'unknown',
}

export enum CoreElementType {
    COMPONENT_ROOT = 'component-root',
    BODY_TAG = 'body-tag',
}

export interface LayerNode {
    domId: string;
    frameId: string;
    instanceId: string | null;
    oid: string | null;
    textContent: string;
    tagName: string;
    isVisible: boolean;
    dynamicType: DynamicType | null;
    coreElementType: CoreElementType | null;
    component: string | null;
    children: string[] | null;
    parent: string | null;
}
```

## Overview

File located at `packages/models/src/element/layers.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
