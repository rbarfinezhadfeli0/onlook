# Documentation: index.ts

## File Metadata
- **Path**: `packages/models/src/style/index.ts`
- **Type**: TypeScript
- **Size**: 465 bytes
- **Lines**: 25

## Source Preview

```ts
export interface StyleChange {
    value: string;
    type: StyleChangeType;
}

export enum StyleChangeType {
    Value = 'value',
    Custom = 'custom',
    Remove = 'remove',
}

export interface TailwindColor {
    name: string;
    originalKey: string;
    lightColor: string;
    darkColor?: string;
    line?: {
        config?: number;
        css?: {
            lightMode?: number;
            darkMode?: number;
        };
    };
    override?: boolean;
}
```

## Overview

File located at `packages/models/src/style/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
