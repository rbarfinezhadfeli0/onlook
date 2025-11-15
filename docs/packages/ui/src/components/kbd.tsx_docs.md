# Documentation: kbd.tsx

## File Metadata
- **Path**: `packages/ui/src/components/kbd.tsx`
- **Type**: TypeScript
- **Size**: 502 bytes
- **Lines**: 15

## Source Preview

```tsx
import type React from 'react';
import { cn } from '../utils';

export function Kbd({ children, className }: { children: React.ReactNode; className?: string }) {
    return (
        <kbd
            className={cn(
                'pointer-events-none inline-flex h-5 select-none items-center gap-1 rounded-sm border bg-muted px-1.5 font-mono text-[10px] font-medium text-muted-foreground opacity-100',
                className,
            )}
        >
            {children}
        </kbd>
    );
}
```

## Overview

File located at `packages/ui/src/components/kbd.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
