# Documentation: steps.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/import/steps.tsx`
- **Type**: TypeScript
- **Size**: 959 bytes
- **Lines**: 25

## Source Preview

```tsx
import type React from 'react';
import { MotionCardContent, MotionCardFooter, MotionCardHeader } from '@onlook/ui/motion-card';
import { MotionConfig } from 'motion/react';
import { AnimatePresence } from 'motion/react';

export const StepHeader = ({ children }: { children: React.ReactNode }) => (
    <MotionCardHeader>{children}</MotionCardHeader>
);

export const StepContent = ({ children }: { children: React.ReactNode }) => (
    <MotionCardContent className="flex items-center w-full min-h-24">
        <MotionConfig transition={{ duration: 0.5, type: 'spring', bounce: 0 }}>
            <AnimatePresence mode="popLayout">{children}</AnimatePresence>
        </MotionConfig>
    </MotionCardContent>
);

export const StepFooter = ({ children }: { children: React.ReactNode }) => (
    <MotionCardFooter
        layout="position"
        className="text-sm pb-6 flex flex-row w-full justify-between"
    >
        {children}
    </MotionCardFooter>
);
```

## Overview

File located at `apps/web/client/src/app/projects/import/steps.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
