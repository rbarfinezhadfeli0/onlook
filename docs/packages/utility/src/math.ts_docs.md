# Documentation: math.ts

## File Metadata
- **Path**: `packages/utility/src/math.ts`
- **Type**: TypeScript
- **Size**: 208 bytes
- **Lines**: 7

## Source Preview

```ts
export function isNearEqual(x: number, y: number, delta: number): boolean {
    return Math.abs(x - y) <= delta;
}

export function mod(x: number, y: number): number {
    return x - y * Math.floor(x / y);
}
```

## Overview

File located at `packages/utility/src/math.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
