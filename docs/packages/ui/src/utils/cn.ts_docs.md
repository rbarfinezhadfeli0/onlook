# Documentation: cn.ts

## File Metadata
- **Path**: `packages/ui/src/utils/cn.ts`
- **Type**: TypeScript
- **Size**: 171 bytes
- **Lines**: 6

## Source Preview

```ts
import { type ClassValue, clsx } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
    return twMerge(clsx(inputs));
}
```

## Overview

File located at `packages/ui/src/utils/cn.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
