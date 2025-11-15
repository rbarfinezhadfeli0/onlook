# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/update-classname-with-font-var/jsx-expression-classname/template-literal-existing/expected.tsx`
- **Type**: TypeScript
- **Size**: 196 bytes
- **Lines**: 7

## Source Preview

```tsx
import React from 'react';
export function Component({
  isActive
}: {
  isActive: boolean;
}) {
  return <div className={`bg-blue-500 ${isActive ? 'active' : 'inactive'} ${inter.variable}`} />;
}
```

## Overview

File located at `packages/fonts/test/data/update-classname-with-font-var/jsx-expression-classname/template-literal-existing/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
