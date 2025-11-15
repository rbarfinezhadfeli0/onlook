# Documentation: textarea.tsx

## File Metadata
- **Path**: `packages/ui/src/components/textarea.tsx`
- **Type**: TypeScript
- **Size**: 735 bytes
- **Lines**: 18

## Source Preview

```tsx
import * as React from 'react';

import { cn } from '../utils';

function Textarea({ className, ...props }: React.ComponentProps<'textarea'>) {
    return (
        <textarea
            data-slot="textarea"
            className={cn(
                'border-input placeholder:text-muted-foreground aria-invalid:ring-destructive/20 dark:aria-invalid:ring-destructive/40 aria-invalid:border-destructive dark:bg-input/30 flex field-sizing-content min-h-16 w-full rounded-md border bg-transparent px-3 py-2 text-base shadow-xs transition-[color,box-shadow] outline-none disabled:cursor-not-allowed disabled:opacity-50 md:text-sm',
                className,
            )}
            {...props}
        />
    );
}

export { Textarea };
```

## Overview

File located at `packages/ui/src/components/textarea.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
