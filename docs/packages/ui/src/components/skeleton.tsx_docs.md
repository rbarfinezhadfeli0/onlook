# Documentation: skeleton.tsx

## File Metadata
- **Path**: `packages/ui/src/components/skeleton.tsx`
- **Type**: TypeScript
- **Size**: 306 bytes
- **Lines**: 13

## Source Preview

```tsx
import { cn } from '../utils';

function Skeleton({ className, ...props }: React.ComponentProps<'div'>) {
    return (
        <div
            data-slot="skeleton"
            className={cn('bg-accent animate-pulse rounded-md', className)}
            {...props}
        />
    );
}

export { Skeleton };
```

## Overview

File located at `packages/ui/src/components/skeleton.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
