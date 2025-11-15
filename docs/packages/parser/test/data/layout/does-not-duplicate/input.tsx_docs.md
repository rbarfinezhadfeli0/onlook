# Documentation: input.tsx

## File Metadata
- **Path**: `packages/parser/test/data/layout/does-not-duplicate/input.tsx`
- **Type**: TypeScript
- **Size**: 999 bytes
- **Lines**: 21

## Source Preview

```tsx
import Script from 'next/script';

export default function Document() {
    return (
        <html>
            <head>
                <title>Test</title>
                <Script type="module" src="https://cdn.jsdelivr.net/gh/onlook-dev/onlook@main/apps/web/client/public/onlook-preload-script.js" strategy="afterInteractive" type="module" id="https://cdn.jsdelivr.net/gh/onlook-dev/onlook@main/apps/web/client/public/onlook-preload-script.js" />
            </head>
            <body>
                <main />
                <Script
                    type="module"
                    src="https://cdn.jsdelivr.net/gh/onlook-dev/onlook@main/apps/web/client/public/onlook-preload-script.js" strategy="afterInteractive" type="module" id="https://cdn.jsdelivr.net/gh/onlook-dev/onlook@main/apps/web/client/public/onlook-preload-script.js"
                    id="onlook-preload-script"
                    strategy="afterInteractive"
                />
            </body>
        </html>
    );
}
```

## Overview

File located at `packages/parser/test/data/layout/does-not-duplicate/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
