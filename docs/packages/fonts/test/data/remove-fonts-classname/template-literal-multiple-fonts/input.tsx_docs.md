# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/remove-fonts-classname/template-literal-multiple-fonts/input.tsx`
- **Type**: TypeScript
- **Size**: 361 bytes
- **Lines**: 13

## Source Preview

```tsx
import React from 'react';

const inter = { variable: 'inter-variable' };
const roboto = { variable: 'roboto-variable' };
const montserrat = { variable: 'montserrat-variable' };

export function Component() {
    return (
        <div
            className={`${inter.variable} text-lg ${roboto.variable} bg-blue-500 ${montserrat.variable}`}
        />
    );
}
```

## Overview

File located at `packages/fonts/test/data/remove-fonts-classname/template-literal-multiple-fonts/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
