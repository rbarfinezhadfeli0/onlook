# Documentation: sonner.tsx

## File Metadata
- **Path**: `packages/ui/src/components/sonner.tsx`
- **Type**: TypeScript
- **Size**: 447 bytes
- **Lines**: 19

## Source Preview

```tsx
'use client';

import { useTheme } from 'next-themes';
import { Toaster as Sonner, type ToasterProps, toast } from 'sonner';

const Toaster = ({ ...props }: ToasterProps) => {
    const { theme = 'system' } = useTheme();

    return (
        <Sonner
            position="bottom-left"
            theme={theme as ToasterProps['theme']}
            className="toaster group"
            {...props}
        />
    );
};

export { Toaster, toast };
```

## Overview

File located at `packages/ui/src/components/sonner.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
