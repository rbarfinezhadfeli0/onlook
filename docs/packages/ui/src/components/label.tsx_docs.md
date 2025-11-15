# Documentation: label.tsx

## File Metadata
- **Path**: `packages/ui/src/components/label.tsx`
- **Type**: TypeScript
- **Size**: 663 bytes
- **Lines**: 21

## Source Preview

```tsx
'use client';

import * as LabelPrimitive from '@radix-ui/react-label';
import * as React from 'react';

import { cn } from '../utils';

function Label({ className, ...props }: React.ComponentProps<typeof LabelPrimitive.Root>) {
    return (
        <LabelPrimitive.Root
            data-slot="label"
            className={cn(
                'flex items-center gap-2 text-sm leading-none font-medium select-none group-data-[disabled=true]:pointer-events-none group-data-[disabled=true]:opacity-50 peer-disabled:cursor-not-allowed peer-disabled:opacity-50',
                className,
            )}
            {...props}
        />
    );
}

export { Label };
```

## Overview

File located at `packages/ui/src/components/label.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
