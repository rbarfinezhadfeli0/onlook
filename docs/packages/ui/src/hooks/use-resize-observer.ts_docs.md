# Documentation: use-resize-observer.ts

## File Metadata
- **Path**: `packages/ui/src/hooks/use-resize-observer.ts`
- **Type**: TypeScript
- **Size**: 599 bytes
- **Lines**: 22

## Source Preview

```ts
import { type RefObject, useEffect, useState } from 'react';

export function useResizeObserver(elementRef: RefObject<Element>): ResizeObserverEntry | undefined {
    const [entry, setEntry] = useState<ResizeObserverEntry>();

    const updateEntry = ([entry]: ResizeObserverEntry[]): void => {
        setEntry(entry);
    };

    useEffect(() => {
        const node = elementRef?.current;
        if (!node) return;

        const observer = new ResizeObserver(updateEntry);

        observer.observe(node);

        return () => observer.disconnect();
    }, [elementRef]);

    return entry;
}
```

## Overview

File located at `packages/ui/src/hooks/use-resize-observer.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
