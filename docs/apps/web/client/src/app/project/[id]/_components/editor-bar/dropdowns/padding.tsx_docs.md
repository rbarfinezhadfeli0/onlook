# Documentation: padding.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/dropdowns/padding.tsx`
- **Type**: TypeScript
- **Size**: 7393 bytes
- **Lines**: 186

## Source Preview

```tsx
'use client';

import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuTrigger,
} from "@onlook/ui/dropdown-menu";
import { Icons } from "@onlook/ui/icons";
import { observer } from "mobx-react-lite";
import { useMemo, useState } from "react";
import { useBoxControl } from "../hooks/use-box-control";
import { useDropdownControl } from "../hooks/use-dropdown-manager";
import { HoverOnlyTooltip } from "../hover-tooltip";
import { InputRange } from "../inputs/input-range";
import { SpacingInputs } from "../inputs/spacing-inputs";
import { ToolbarButton } from "../toolbar-button";

export enum PaddingTab {
    ALL = "all",
    INDIVIDUAL = "individual"
}

export const SIDE_ORDER = ['top', 'right', 'bottom', 'left'] as const; // !!!! DO NOT CHANGE THE ORDER !!!!

const PADDING_ICON_MAP: Record<string, typeof Icons.PaddingEmpty> = {
    'TRBL': Icons.PaddingFull,
    'TRB': Icons.PaddingTRB,
    'TRL': Icons.PaddingTRL,
    'TBL': Icons.PaddingTBL,
    'RBL': Icons.PaddingRBL,
    'TR': Icons.PaddingTR,
    'TB': Icons.PaddingTB,
    'TL': Icons.PaddingTL,
    'RB': Icons.PaddingRB,
    'RL': Icons.PaddingRL,
    'BL': Icons.PaddingBL,
    'T': Icons.PaddingTop,
    'R': Icons.PaddingRight,
    'B': Icons.PaddingBottom,
    'L': Icons.PaddingLeft,
};

export const Padding = observer(() => {
    const { boxState, handleBoxChange, handleUnitChange, handleIndividualChange } = useBoxControl('padding');

    const { isOpen, onOpenChange } = useDropdownControl({
        id: 'padding-dropdown'
    });

    const areAllPaddingsEqual = useMemo((): boolean => {
        const paddings = {
            top: boxState.paddingTop.num ?? 0,
            right: boxState.paddingRight.num ?? 0,
            bottom: boxState.paddingBottom.num ?? 0,
            left: boxState.paddingLeft.num ?? 0,
        };

        const values = Object.values(paddings);

        return values.every(val => val === values[0]);
    }, [boxState.paddingTop.num, boxState.paddingRight.num, boxState.paddingBottom.num, boxState.paddingLeft.num]);

    const [activeTab, setActiveTab] = useState<PaddingTab>(areAllPaddingsEqual ? PaddingTab.ALL : PaddingTab.INDIVIDUAL);

    const getPaddingIcon = () => {
        const paddings = {
            top: boxState.paddingTop.num ?? 0,
            right: boxState.paddingRight.num ?? 0,
            bottom: boxState.paddingBottom.num ?? 0,
            left: boxState.paddingLeft.num ?? 0,
        };

        const values = Object.values(paddings);
        const nonZeroValues = values.filter(val => val > 0);

        // All zero
        if (nonZeroValues.length === 0) {
            return Icons.PaddingEmpty;
        }

        // All same non-zero values
        const allSame = nonZeroValues.length === 4 &&
            nonZeroValues.every(val => val === nonZeroValues[0]) &&
            nonZeroValues[0] !== 0;
        if (allSame) {
            return Icons.PaddingFull;
        }

        // Create a pattern string for active sides in consistent order (T-R-B-L)
        const activeSides = SIDE_ORDER
            .filter(side => paddings[side] > 0)
            .map(side => side.charAt(0).toUpperCase())
            .join('');


        return PADDING_ICON_MAP[activeSides] ?? Icons.PaddingEmpty;
    };

    const getPaddingDisplay = () => {
        const top = boxState.paddingTop.num ?? 0;
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/editor-bar/dropdowns/padding.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
