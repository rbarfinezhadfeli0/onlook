# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/remove-fonts-classname/template-literal-complex-expressions/expected.tsx`
- **Type**: TypeScript
- **Size**: 223 bytes
- **Lines**: 7

## Source Preview

```tsx
import React from 'react';
const inter = {
  variable: 'inter-variable'
};
const isActive = true;
export function Component() {
  return <div className={`text-lg ${isActive ? 'font-bold' : 'font-normal'} bg-blue-500`} />;
}
```

## Overview

File located at `packages/fonts/test/data/remove-fonts-classname/template-literal-complex-expressions/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
