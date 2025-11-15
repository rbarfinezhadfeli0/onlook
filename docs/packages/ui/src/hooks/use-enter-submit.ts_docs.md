# Documentation: use-enter-submit.ts

## File Metadata
- **Path**: `packages/ui/src/hooks/use-enter-submit.ts`
- **Type**: TypeScript
- **Size**: 592 bytes
- **Lines**: 17

## Source Preview

```ts
import { type RefObject, useRef } from 'react';

export function useEnterSubmit(): {
    formRef: RefObject<HTMLFormElement | null>;
    onKeyDown: (event: React.KeyboardEvent<HTMLTextAreaElement>) => void;
} {
    const formRef = useRef<HTMLFormElement>(null);

    const handleKeyDown = (event: React.KeyboardEvent<HTMLTextAreaElement>): void => {
        if (event.key === 'Enter' && !event.shiftKey && !event.nativeEvent.isComposing) {
            formRef.current?.requestSubmit();
            event.preventDefault();
        }
    };

    return { formRef, onKeyDown: handleKeyDown };
}
```

## Overview

File located at `packages/ui/src/hooks/use-enter-submit.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
