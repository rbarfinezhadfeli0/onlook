# Documentation: classes.ts

## File Metadata
- **Path**: `packages/models/src/element/classes.ts`
- **Type**: TypeScript
- **Size**: 211 bytes
- **Lines**: 11

## Source Preview

```ts
interface ParsedClasses {
    type: 'classes';
    value: string[];
}

interface ClassParsingError {
    type: 'error';
    reason: string;
}

export type ClassParsingResult = ParsedClasses | ClassParsingError;
```

## Overview

File located at `packages/models/src/element/classes.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
