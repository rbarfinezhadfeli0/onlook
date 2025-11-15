# Documentation: code.ts

## File Metadata
- **Path**: `packages/models/src/chat/message/code.ts`
- **Type**: TypeScript
- **Size**: 179 bytes
- **Lines**: 10

## Source Preview

```ts
export interface CodeBlock {
    fileName?: string;
    language?: string;
    content: string;
}

export interface CodeSearchReplace {
    search: string;
    replace: string;
}
```

## Overview

File located at `packages/models/src/chat/message/code.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
