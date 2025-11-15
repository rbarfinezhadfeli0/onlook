# Documentation: high-demand.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/hero/high-demand.tsx`
- **Type**: TypeScript
- **Size**: 749 bytes
- **Lines**: 23

## Source Preview

```tsx
import { motion } from 'motion/react';

export function HighDemand() {
    // TODO: Use feature flags
    const isHighDemand = false;

    if (!isHighDemand) {
        return null;
    }

    return (
        <motion.p
            className="max-w-xl text-center mt-2 p-2 bg-amber-900/80 rounded-xl border border-amber-300 text-sm text-amber-300 px-4"
            initial={{ opacity: 0, filter: "blur(4px)" }}
            animate={{ opacity: 1, filter: "blur(0px)" }}
            transition={{ duration: 0.6, delay: 0.15, ease: "easeOut" }}
            style={{ willChange: "opacity, filter", transform: "translateZ(0)" }}
        >
            {"We're currently experiencing high demand. Project may fail to create."}
        </motion.p>
    );
}
```

## Overview

File located at `apps/web/client/src/app/_components/hero/high-demand.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
