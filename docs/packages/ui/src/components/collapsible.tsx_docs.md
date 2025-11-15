# Documentation: collapsible.tsx

## File Metadata
- **Path**: `packages/ui/src/components/collapsible.tsx`
- **Type**: TypeScript
- **Size**: 747 bytes
- **Lines**: 19

## Source Preview

```tsx
import * as CollapsiblePrimitive from '@radix-ui/react-collapsible';

function Collapsible({ ...props }: React.ComponentProps<typeof CollapsiblePrimitive.Root>) {
    return <CollapsiblePrimitive.Root data-slot="collapsible" {...props} />;
}

function CollapsibleTrigger({
    ...props
}: React.ComponentProps<typeof CollapsiblePrimitive.CollapsibleTrigger>) {
    return <CollapsiblePrimitive.CollapsibleTrigger data-slot="collapsible-trigger" {...props} />;
}

function CollapsibleContent({
    ...props
}: React.ComponentProps<typeof CollapsiblePrimitive.CollapsibleContent>) {
    return <CollapsiblePrimitive.CollapsibleContent data-slot="collapsible-content" {...props} />;
}

export { Collapsible, CollapsibleTrigger, CollapsibleContent };
```

## Overview

File located at `packages/ui/src/components/collapsible.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
