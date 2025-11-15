# Documentation: separator.tsx

## File Metadata
- **Path**: `packages/ui/src/components/separator.tsx`
- **Type**: TypeScript
- **Size**: 780 bytes
- **Lines**: 28

## Source Preview

```tsx
'use client';

import * as SeparatorPrimitive from '@radix-ui/react-separator';
import * as React from 'react';

import { cn } from '../utils';

function Separator({
    className,
    orientation = 'horizontal',
    decorative = true,
    ...props
}: React.ComponentProps<typeof SeparatorPrimitive.Root>) {
    return (
        <SeparatorPrimitive.Root
            data-slot="separator-root"
            decorative={decorative}
            orientation={orientation}
            className={cn(
                'bg-border shrink-0 data-[orientation=horizontal]:h-px data-[orientation=horizontal]:w-full data-[orientation=vertical]:h-full data-[orientation=vertical]:w-px',
                className,
            )}
            {...props}
        />
    );
}

export { Separator };
```

## Overview

File located at `packages/ui/src/components/separator.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
