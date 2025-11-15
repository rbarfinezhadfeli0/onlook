# Documentation: expected.tsx

## File Metadata
- **Path**: `packages/parser/test/data/layout/wraps-plain-children/expected.tsx`
- **Type**: TypeScript
- **Size**: 395 bytes
- **Lines**: 3

## Source Preview

```tsx
import React from 'react';import Script from "next/script";
export default function Layout({ children }: {children: React.ReactNode;}) {
  return <html lang="en"><body><Script src="https://cdn.jsdelivr.net/gh/onlook-dev/onlook@d3887f2/apps/web/client/public/onlook-preload-script.js" strategy="afterInteractive" type="module" id="onlook-preload-script"></Script>
      {children}</body></html>;}
```

## Overview

File located at `packages/parser/test/data/layout/wraps-plain-children/expected.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
