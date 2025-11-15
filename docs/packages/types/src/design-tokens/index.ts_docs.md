# Documentation: index.ts

## File Metadata
- **Path**: `packages/types/src/design-tokens/index.ts`
- **Type**: TypeScript
- **Size**: 270 bytes
- **Lines**: 12

## Source Preview

```ts
// W3C design tokens https://design-tokens.github.io/community-group/format

export interface ColorToken {
    $value: string;
    $type: 'color';
}

export type DesignToken = ColorToken;

export interface DesignTokens {
    [key: string]: DesignToken | DesignTokens;
}
```

## Overview

File located at `packages/types/src/design-tokens/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
