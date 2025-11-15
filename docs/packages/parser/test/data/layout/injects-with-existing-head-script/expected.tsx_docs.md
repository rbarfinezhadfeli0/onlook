# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/parser/test/data/layout/injects-with-existing-head-script/expected.tsx`
- **Type**: TypeScript
- **Size**: 511 bytes
- **Lines**: 13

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
            
        <Script src="https://cdn.jsdelivr.net/gh/onlook-dev/onlook@d3887f2/apps/web/client/public/onlook-preload-script.js" strategy="afterInteractive" type="module" id="onlook-preload-script"></Script>
      </body>
        </html>);}
```

## Overview

File located at `packages/parser/test/data/layout/injects-with-existing-head-script/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
