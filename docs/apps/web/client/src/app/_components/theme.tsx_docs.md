# Documentation: theme.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/theme.tsx`
- **Type**: TypeScript
- **Size**: 305 bytes
- **Lines**: 11

## Source Preview

```tsx
'use client';

import { ThemeProvider as NextThemesProvider } from 'next-themes';
import * as React from 'react';

export function ThemeProvider({
    children,
    ...props
}: React.ComponentProps<typeof NextThemesProvider>) {
    return <NextThemesProvider {...props}>{children}</NextThemesProvider>;
}
```

## Overview

File located at `apps/web/client/src/app/_components/theme.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
