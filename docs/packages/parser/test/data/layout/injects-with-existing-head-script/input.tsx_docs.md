# Documentation: input.tsx

## File Metadata
- **Path**: `packages/parser/test/data/layout/injects-with-existing-head-script/input.tsx`
- **Type**: TypeScript
- **Size**: 314 bytes
- **Lines**: 14

## Source Preview

```tsx
import Script from 'next/script';
import React from 'react';
export default function Layout() {
    return (
        <html>
            <head>
                <Script src="https://example.com/other.js" />
            </head>
            <body>
                <main />
            </body>
        </html>
    );
}
```

## Overview

File located at `packages/parser/test/data/layout/injects-with-existing-head-script/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
