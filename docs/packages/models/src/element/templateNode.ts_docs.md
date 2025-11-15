# Documentation: templateNode.ts

## File Metadata
- **Path**: `packages/models/src/element/templateNode.ts`
- **Type**: TypeScript
- **Size**: 489 bytes
- **Lines**: 21

## Source Preview

```ts
import { type CoreElementType, type DynamicType } from './layers';

export interface TemplateNode {
    path: string;
    branchId: string;
    startTag: TemplateTag;
    endTag: TemplateTag | null;
    component: string | null;
    dynamicType: DynamicType | null;
    coreElementType: CoreElementType | null;
}

export interface TemplateTag {
    start: TemplateTagPosition;
    end: TemplateTagPosition;
}

export interface TemplateTagPosition {
    line: number;
    column: number;
}
```

## Overview

File located at `packages/models/src/element/templateNode.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
