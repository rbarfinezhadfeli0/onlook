# Documentation: index.ts

## File Metadata
- **Path**: `packages/models/src/code/index.ts`
- **Type**: TypeScript
- **Size**: 743 bytes
- **Lines**: 39

## Source Preview

```ts
import { type CodeAction } from '../actions/code';

export interface CodeDiffRequest {
    oid: string;
    branchId: string;
    attributes: Record<string, any>;
    textContent: string | null;
    overrideClasses: boolean | null;
    structureChanges: CodeAction[];
}

export interface CodeDiff {
    original: string;
    generated: string;
    path: string;
}

export type FileToRequests = Map<
    string,
    {
        oidToRequest: Map<string, CodeDiffRequest>;
        content: string;
    }
>;

export interface CodePosition {
    line: number;
    column: number;
}

export interface CodeRange {
    start: CodePosition;
    end: CodePosition;
}

export interface CodeNavigationTarget {
    filePath: string;
    range: CodeRange;
}
```

## Overview

File located at `packages/models/src/code/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
