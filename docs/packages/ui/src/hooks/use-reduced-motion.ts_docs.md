# Documentation: use-reduced-motion.ts

## File Metadata
- **Path**: `packages/ui/src/hooks/use-reduced-motion.ts`
- **Type**: TypeScript
- **Size**: 593 bytes
- **Lines**: 19

## Source Preview

```ts
import { useEffect, useState } from 'react';

export function useReducedMotion() {
    const [prefersReducedMotion, setPrefersReducedMotion] = useState(false);

    useEffect(() => {
        function onChange(event: MediaQueryListEvent) {
            setPrefersReducedMotion(event.matches);
        }

        const result = matchMedia('(prefers-reduced-motion: reduce)');
        result.addEventListener('change', onChange);
        setPrefersReducedMotion(result.matches);

        return () => result.removeEventListener('change', onChange);
    }, []);

    return prefersReducedMotion;
}
```

## Overview

File located at `packages/ui/src/hooks/use-reduced-motion.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
