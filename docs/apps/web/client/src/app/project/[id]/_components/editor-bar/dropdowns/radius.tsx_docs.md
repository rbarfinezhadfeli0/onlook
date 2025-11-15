# Documentation: radius.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/dropdowns/radius.tsx`
- **Type**: TypeScript
- **Size**: 7483 bytes
- **Lines**: 167

## Source Preview

```tsx
'use client';

import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuTrigger,
} from "@onlook/ui/dropdown-menu";
import { Icons } from "@onlook/ui/icons";
import { cn } from "@onlook/ui/utils";
import { observer } from "mobx-react-lite";
import { useState } from "react";
import { useBoxControl } from "../hooks/use-box-control";
import { useDropdownControl } from "../hooks/use-dropdown-manager";
import { HoverOnlyTooltip } from "../hover-tooltip";
import { InputRange } from "../inputs/input-range";
import { SpacingInputs } from "../inputs/spacing-inputs";
import { ToolbarButton } from "../toolbar-button";

export const Radius = observer(() => {
    const [activeTab, setActiveTab] = useState('all');
    const { boxState, handleBoxChange, handleUnitChange, handleIndividualChange } = useBoxControl('radius');

    const { isOpen, onOpenChange } = useDropdownControl({
        id: 'radius-dropdown'
    });

    const getRadiusIcon = () => {
        const topLeft = boxState.borderTopLeftRadius.num ?? 0;
        const topRight = boxState.borderTopRightRadius.num ?? 0;
        const bottomRight = boxState.borderBottomRightRadius.num ?? 0;
        const bottomLeft = boxState.borderBottomLeftRadius.num ?? 0;

        // No radius on any corner
        if (!topLeft && !topRight && !bottomRight && !bottomLeft) {
            return Icons.RadiusEmpty;
        }

        // All corners have the same non-zero radius
        const allSame = topLeft === topRight && topRight === bottomRight && bottomRight === bottomLeft && topLeft;
        if (allSame) {
            return Icons.RadiusFull;
        }

        // All corners have some radius but values differ
        if (topLeft && topRight && bottomRight && bottomLeft) {
            return Icons.RadiusFull;
        }

        // Three corners
        if (!topLeft && topRight && bottomRight && bottomLeft) return Icons.RadiusTRBRBL;
        if (topLeft && !topRight && bottomRight && bottomLeft) return Icons.RadiusBRBLTL;
        if (topLeft && topRight && !bottomRight && bottomLeft) return Icons.RadiusTRBLTL;
        if (topLeft && topRight && bottomRight && !bottomLeft) return Icons.RadiusTRBRTL;

        // Two corners
        if (topRight && bottomRight && !topLeft && !bottomLeft) return Icons.RadiusTRBR;
        if (topRight && topLeft && !bottomRight && !bottomLeft) return Icons.RadiusTRTL;
        if (topLeft && bottomRight && !topRight && !bottomLeft) return Icons.RadiusBRTL;
        if (bottomRight && bottomLeft && !topLeft && !topRight) return Icons.RadiusBRBL;
        if (bottomLeft && topLeft && !topRight && !bottomRight) return Icons.RadiusBLTL;
        if (topRight && bottomLeft && !topLeft && !bottomRight) return Icons.RadiusTRBL;

        // Single corner
        if (topLeft) return Icons.RadiusTL;
        if (topRight) return Icons.RadiusTR;
        if (bottomRight) return Icons.RadiusBR;
        if (bottomLeft) return Icons.RadiusBL;

        return Icons.RadiusFull;
    };


    const getRadiusDisplay = () => {
        const topLeft = boxState.borderTopLeftRadius.num ?? 0;
        const topRight = boxState.borderTopRightRadius.num ?? 0;
        const bottomRight = boxState.borderBottomRightRadius.num ?? 0;
        const bottomLeft = boxState.borderBottomLeftRadius.num ?? 0;

        if (boxState.borderRadius.num === 9999) {
            return 'Full';
        }

        // If all are zero, return null
        if (topLeft === 0 && topRight === 0 && bottomRight === 0 && bottomLeft === 0) {
            return null;
        }

        // Get all non-zero values
        const nonZeroValues = [topLeft, topRight, bottomRight, bottomLeft].filter(val => val !== 0);

        // If all non-zero values are the same
        if (nonZeroValues.length > 0 && nonZeroValues.every(val => val === nonZeroValues[0])) {
            return boxState.borderRadius.unit === 'px' ? `${nonZeroValues[0]}` : `${boxState.borderRadius.value}`;
        }

        // If values are different
        return 'Mixed';
    };

    const RadiusIcon = getRadiusIcon();
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/editor-bar/dropdowns/radius.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
