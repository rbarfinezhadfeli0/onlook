# Documentation: index.ts

## File Metadata
- **Path**: `packages/models/src/tools/index.ts`
- **Type**: TypeScript
- **Size**: 473 bytes
- **Lines**: 23

## Source Preview

```ts
export interface WebSearchResult {
    result: {
        title: string;
        url: string;
        text: string;
        publishedDate: string | null;
        author: string | null;
    }[];
    error: string | null;
}

export interface CheckErrorsResult {
    success: boolean;
    message: string;
    errors: {
        sourceId: string;
        type: string;
        content: string;
        branchId: string;
        branchName: string;
    }[];
    count: number;
}
```

## Overview

File located at `packages/models/src/tools/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
