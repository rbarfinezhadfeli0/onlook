# Documentation: input.tsx

## File Metadata
- **Path**: `packages/parser/test/data/layout/removes-deprecated-script/input.tsx`
- **Type**: TypeScript
- **Size**: 352 bytes
- **Lines**: 14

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
            </body>
        </html>
    );
}
```

## Overview

File located at `packages/parser/test/data/layout/removes-deprecated-script/input.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
