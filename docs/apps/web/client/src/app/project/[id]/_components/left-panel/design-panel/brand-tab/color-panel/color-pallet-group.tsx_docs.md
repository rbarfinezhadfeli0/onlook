# Documentation: color-pallet-group.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/brand-tab/color-panel/color-pallet-group.tsx`
- **Type**: TypeScript
- **Size**: 20855 bytes
- **Lines**: 366

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { SystemTheme } from '@onlook/models/assets';
import type { TailwindColor } from '@onlook/models/style';
import { Button } from '@onlook/ui/button';
import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuItem,
    DropdownMenuTrigger,
} from '@onlook/ui/dropdown-menu';
import { Icons } from '@onlook/ui/icons';
import { Tooltip, TooltipContent, TooltipPortal, TooltipTrigger } from '@onlook/ui/tooltip';
import { Color, generateUniqueName, toNormalCase } from '@onlook/utility';
import { useState } from 'react';
import { ColorNameInput } from './color-name-input';
import { ColorPopover } from './color-popover';

interface BrandPalletGroupProps {
    title: string;
    colors: TailwindColor[];
    theme: SystemTheme;
    onRename: (groupName: string, newName: string) => void;
    onDelete: (colorName?: string) => void;
    onColorChange?: (
        groupName: string,
        colorIndex: number,
        newColor: Color,
        newName: string,
        parentName?: string,
    ) => void;
    onColorChangeEnd?: (
        groupName: string,
        colorIndex: number,
        newColor: Color,
        newName: string,
        parentName?: string,
    ) => void;
    onDuplicate?: (colorName: string) => void;
    isDefaultPalette?: boolean;
}

export const BrandPalletGroup = ({
    title,
    colors,
    theme,
    onRename,
    onDelete,
    onColorChange,
    onColorChangeEnd,
    onDuplicate,
    isDefaultPalette = false,
}: BrandPalletGroupProps) => {
    const [editingColorIndex, setEditingColorIndex] = useState<number | null>(null);
    const [isAddingNewColor, setIsAddingNewColor] = useState(false);
    const [isRenaming, setIsRenaming] = useState(false);
    const editorEngine = useEditorEngine();
    const themeManager = editorEngine.theme;
    const existedName = colors.map((color) => color.name);

    const handleColorChange = (
        index: number,
        newColor: Color,
        newName: string,
        parentName?: string,
    ) => {
        if (onColorChange) {
            onColorChange(title, index, newColor, newName, parentName);
        }
    };

    const handleColorChangeEnd = (
        index: number,
        newColor: Color,
        newName: string,
        parentName?: string,
    ) => {
        if (onColorChangeEnd) {
            onColorChangeEnd(title, index, newColor, newName, parentName);
        }
        setEditingColorIndex(null);
        setIsAddingNewColor(false);
    };

    const getColorValue = (color: TailwindColor) => {
        return theme === SystemTheme.DARK
            ? (color.darkColor ?? color.lightColor)
            : color.lightColor;
    };

    const handleRenameClick = () => {
        setIsRenaming(true);
    };

    const handleViewInCode = (color: TailwindColor) => {
        if (!color.line?.config) {
            return;
        }

        const line =
            theme === SystemTheme.DARK ? color.line.css?.darkMode : color.line.css?.lightMode;
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/brand-tab/color-panel/color-pallet-group.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
