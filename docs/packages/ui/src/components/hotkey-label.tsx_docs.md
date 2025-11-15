# Documentation: hotkey-label.tsx

## File Metadata
- **Path**: `packages/ui/src/components/hotkey-label.tsx`
- **Type**: TypeScript
- **Size**: 694 bytes
- **Lines**: 23

## Source Preview

```tsx
import { cn } from '../utils';
import { Kbd } from './kbd';

export type Hotkey = {
    command: string;
    description: string;
    readableCommand: string;
};

export function HotkeyLabel({ hotkey, className }: { hotkey: Hotkey; className?: string }) {
    return (
        <span className={cn('flex items-center space-x-2', className)}>
            <span>{hotkey.description}</span>

            <Kbd>
                <span
                    className="inline-grid grid-flow-col auto-cols-max gap-1.5 items-center text-xs [&_kbd]:text-[1.1em]"
                    dangerouslySetInnerHTML={{ __html: hotkey.readableCommand }}
                />
            </Kbd>
        </span>
    );
}
```

## Overview

File located at `packages/ui/src/components/hotkey-label.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
