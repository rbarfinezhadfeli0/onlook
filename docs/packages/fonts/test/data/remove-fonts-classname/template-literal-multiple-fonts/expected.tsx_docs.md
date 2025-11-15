# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/fonts/test/data/remove-fonts-classname/template-literal-multiple-fonts/expected.tsx`
- **Type**: TypeScript
- **Size**: 285 bytes
- **Lines**: 12

## Source Preview

```tsx
import React from 'react';
const inter = {
  variable: 'inter-variable'
};
const roboto = {
  variable: 'roboto-variable'
};
const montserrat = {
  variable: 'montserrat-variable'
};
export function Component() {
  return <div className={`text-lg ${roboto.variable} bg-blue-500`} />;
}
```

## Overview

File located at `packages/fonts/test/data/remove-fonts-classname/template-literal-multiple-fonts/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
