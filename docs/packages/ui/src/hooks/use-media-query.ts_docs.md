# Documentation: use-media-query.ts

## File Metadata
- **Path**: `packages/ui/src/hooks/use-media-query.ts`
- **Type**: TypeScript
- **Size**: 504 bytes
- **Lines**: 19

## Source Preview

```ts
import { useEffect, useState } from 'react';

export function useMediaQuery(query: string) {
    const [value, setValue] = useState(false);

    useEffect(() => {
        function onChange(event: MediaQueryListEvent) {
            setValue(event.matches);
        }

        const result = matchMedia(query);
        result.addEventListener('change', onChange);
        setValue(result.matches);

        return () => result.removeEventListener('change', onChange);
    }, [query]);

    return value;
}
```

## Overview

File located at `packages/ui/src/hooks/use-media-query.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
