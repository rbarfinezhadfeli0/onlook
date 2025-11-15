# Documentation: input.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/remove-fonts-classname/template-literal-specific-font/input.tsx`
- **Type**: TypeScript
- **Size**: 234 bytes
- **Lines**: 8

## Source Preview

```tsx
import React from 'react';

const inter = { variable: 'inter-variable' };
const roboto = { variable: 'roboto-variable' };

export function Component() {
    return <div className={`${inter.variable} ${roboto.variable} text-lg`} />;
}
```

## Overview

File located at `packages/fonts/test/data/remove-fonts-classname/template-literal-specific-font/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
