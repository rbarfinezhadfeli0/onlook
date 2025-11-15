# Documentation: color-picker.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/inputs/color-picker.tsx`
- **Type**: TypeScript
- **Size**: 33395 bytes
- **Lines**: 795

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { SystemTheme } from '@onlook/models/assets';
import type { TailwindColor } from '@onlook/models/style';
import {
    ColorPicker,
    Gradient,
    type GradientState
} from '@onlook/ui/color-picker';
import { parseGradientFromCSS } from '@onlook/ui/color-picker/Gradient';
import { Icons } from '@onlook/ui/icons';
import { Input } from '@onlook/ui/input';
import { Separator } from '@onlook/ui/separator';
import { Tabs, TabsContent, TabsList, TabsTrigger } from '@onlook/ui/tabs';
import { cn } from '@onlook/ui/utils';
import { Color, toNormalCase, type Palette } from '@onlook/utility';
import { useCallback, useEffect, useRef, useState } from 'react';
import { useGradientUpdate } from '../hooks/use-gradient-update';
import { HoverOnlyTooltip } from '../hover-tooltip';
import { hasGradient } from '../utils/gradient';

const ColorGroup = ({
    name,
    colors,
    onColorSelect,
    isDefault = false,
    isExpanded = true,
    selectedColor,
}: {
    name: string;
    colors: TailwindColor[];
    onColorSelect: (color: TailwindColor) => void;
    isDefault?: boolean;
    isExpanded?: boolean;
    selectedColor?: Color;
}) => {
    const [expanded, setExpanded] = useState(true);
    const selectedRef = useRef<HTMLDivElement | null>(null);

    useEffect(() => {
        setExpanded(isExpanded);
    }, [isExpanded]);

    useEffect(() => {
        if (selectedRef.current) {
            selectedRef.current.scrollIntoView({ block: 'center' });
        }
    }, [expanded]);

    return (
        <div className="w-full group">
            <button
                aria-label={`Toggle ${expanded ? 'closed' : 'open'}`}
                className="sticky top-0 z-10 bg-background rounded flex items-center p-1 w-full"
                onClick={() => setExpanded(!expanded)}
            >
                <div className="flex items-center gap-1 flex-1">
                    <span className="text-xs font-normal capitalize">{toNormalCase(name)}</span>
                    {isDefault && (
                        <span className="ml-2 text-xs text-muted-foreground">Default</span>
                    )}
                </div>
                {expanded ? <Icons.ChevronUp /> : <Icons.ChevronDown />}
            </button>

            {expanded &&
                colors.map((color) => {
                    const isSelected =
                        selectedColor && Color.from(color.lightColor).isEqual(selectedColor);

                    return (
                        <div
                            key={color.name}
                            ref={isSelected ? selectedRef : undefined}
                            className={`flex items-center gap-1.5 rounded-md p-1 hover:bg-background-secondary hover:cursor-pointer 
                                ${isSelected ? 'bg-background-tertiary' : ''}`}
                            onClick={() => onColorSelect(color)}
                        >
                            <div
                                className="w-5 h-5 rounded-sm"
                                style={{ backgroundColor: color.lightColor }}
                            />
                            <span className="text-xs font-normal truncate max-w-32">
                                {toNormalCase(color.name)}
                            </span>
                            {isSelected && (
                                <Icons.CheckCircled className="ml-auto text-primary w-4 h-4" />
                            )}
                        </div>
                    );
                })}
        </div>
    );
};

enum TabValue {
    BRAND = 'brand',
    CUSTOM = 'custom',
    GRADIENT = 'gradient',
}
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/editor-bar/inputs/color-picker.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
