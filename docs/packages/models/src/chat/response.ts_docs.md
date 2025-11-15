# Documentation: response.ts

## File Metadata
- **Path**: `packages/models/src/chat/response.ts`
- **Type**: TypeScript
- **Size**: 176 bytes
- **Lines**: 10

## Source Preview

```ts
export interface Usage {
    period: 'day' | 'month';
    usageCount: number;
    limitCount: number;
}

export interface UsageResult {
    daily: Usage;
    monthly: Usage;
}
```

## Overview

File located at `packages/models/src/chat/response.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
