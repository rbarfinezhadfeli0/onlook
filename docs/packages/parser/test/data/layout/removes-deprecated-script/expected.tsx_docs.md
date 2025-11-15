# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/parser/test/data/layout/removes-deprecated-script/expected.tsx`
- **Type**: TypeScript
- **Size**: 549 bytes
- **Lines**: 13

## Source Preview

```tsx
import Script from 'next/script';
export default function Document() {
  return (
    <html>
            <head>
                <title>Test</title>
                <Script type="module" src="https://some-url/onlook-dev/web/script.js" />
            </head>
            <body>
                <main />
            
        <Script src="https://cdn.jsdelivr.net/gh/onlook-dev/onlook@d3887f2/apps/web/client/public/onlook-preload-script.js" strategy="afterInteractive" type="module" id="onlook-preload-script"></Script>
      </body>
        </html>);}
```

## Overview

File located at `packages/parser/test/data/layout/removes-deprecated-script/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
