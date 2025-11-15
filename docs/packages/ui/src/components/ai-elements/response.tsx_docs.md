# Documentation: response.tsx

## File Metadata
- **Path**: `packages/ui/src/components/ai-elements/response.tsx`
- **Type**: TypeScript
- **Size**: 548 bytes
- **Lines**: 19

## Source Preview

```tsx
'use client';

import { type ComponentProps, memo } from 'react';
import { Streamdown } from 'streamdown';
import { cn } from '../../utils';

type ResponseProps = ComponentProps<typeof Streamdown>;

export const Response = memo(
    ({ className, ...props }: ResponseProps) => (
        <Streamdown
            className={cn('size-full [&>*:first-child]:mt-0 [&>*:last-child]:mb-0', className)}
            {...props}
        />
    ),
    (prevProps, nextProps) => prevProps.children === nextProps.children,
);

Response.displayName = 'Response';
```

## Overview

File located at `packages/ui/src/components/ai-elements/response.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
