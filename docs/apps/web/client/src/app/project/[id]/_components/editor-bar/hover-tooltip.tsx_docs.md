# Documentation: hover-tooltip.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/hover-tooltip.tsx`
- **Type**: TypeScript
- **Size**: 838 bytes
- **Lines**: 34

## Source Preview

```tsx
import { Tooltip, TooltipTrigger, TooltipContent } from "@onlook/ui/tooltip";
import type { ReactNode } from "react";

interface HoverOnlyTooltipProps {
  children: ReactNode;
  content: ReactNode;
  side?: "top" | "right" | "bottom" | "left";
  className?: string;
  hideArrow?: boolean;
  disabled?: boolean;
  sideOffset?: number;
}

export function HoverOnlyTooltip({
  children,
  content,
  side = "bottom",
  className,
  hideArrow = true,
  disabled = false,
  sideOffset = 5,
}: HoverOnlyTooltipProps) {
  if (disabled) {
    return <>{children}</>;
  }

  return (
    <Tooltip disableHoverableContent>
      <TooltipTrigger asChild>{children}</TooltipTrigger>
      <TooltipContent side={side} className={className} hideArrow={hideArrow} sideOffset={sideOffset}>
        {content}
      </TooltipContent>
    </Tooltip>
  );
} 
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/editor-bar/hover-tooltip.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
