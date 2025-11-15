# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/remove-fonts-classname/template-literal-complex-expressions/input.tsx`
- **Type**: TypeScript
- **Size**: 280 bytes
- **Lines**: 12

## Source Preview

```tsx
import React from 'react';

const inter = { variable: 'inter-variable' };
const isActive = true;

export function Component() {
    return (
        <div
            className={`${inter.variable} text-lg ${isActive ? 'font-bold' : 'font-normal'} bg-blue-500`}
        />
    );
}
```

## Overview

File located at `packages/fonts/test/data/remove-fonts-classname/template-literal-complex-expressions/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
