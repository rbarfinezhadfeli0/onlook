# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/parser/test/data/layout/injects-at-bottom/expected.tsx`
- **Type**: TypeScript
- **Size**: 436 bytes
- **Lines**: 10

## Source Preview

```tsx
import React from 'react';import Script from "next/script";
export default function Layout() {
  return (
    <html>
            <body>
                <main />
                <footer />
            
        <Script src="https://cdn.jsdelivr.net/gh/onlook-dev/onlook@d3887f2/apps/web/client/public/onlook-preload-script.js" strategy="afterInteractive" type="module" id="onlook-preload-script"></Script>
      </body>
        </html>);}
```

## Overview

File located at `packages/parser/test/data/layout/injects-at-bottom/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
