# div-selected.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/div-selected.tsx`
- **Extension**: .tsx
- **Size**: 3,561 characters, 326 words, 101 lines
- **Language**: typescript

## Original Source

```typescript
'use client';

import React, { memo } from 'react';
import { Border } from './dropdowns/border';
import { BorderColor } from './dropdowns/border-color';
import { ColorBackground } from './dropdowns/color-background';
import { Display } from './dropdowns/display';
import { Height } from './dropdowns/height';
import { Margin } from './dropdowns/margin';
import { Opacity } from './dropdowns/opacity';
import { Padding } from './dropdowns/padding';
import { Radius } from './dropdowns/radius';
import { Width } from './dropdowns/width';
import { useDropdownControl } from './hooks/use-dropdown-manager';
import { useMeasureGroup } from './hooks/use-measure-group';
import { OverflowMenu } from './overflow-menu';
import { InputSeparator } from './separator';
import { FontFamilySelector } from './text-inputs/font/font-family-selector';
import { FontSizeSelector } from './text-inputs/font/font-size';
import { FontWeightSelector } from './text-inputs/font/font-weight';
import { TextColor } from './text-inputs/text-color';
import { TextAlignSelector } from './text-inputs/text-align';
import { InputImage } from './inputs/input-image';
import { AdvancedTypography } from './text-inputs/advanced-typography';

// Group definitions for the div-selected toolbar
export const DIV_SELECTED_GROUPS = [

    {
        key: 'base',
        label: 'Base',
        components: [<ColorBackground />, <InputImage />, <Border />, <BorderColor />, <Radius />],
    },
    {
        key: 'layout',
        label: 'Layout',
        components: [<Display />, <Padding />, <Margin />],
    },
    {
        key: 'font',
        label: 'Font',
        components: [
            <FontFamilySelector />,
            <InputSeparator />,
            <FontWeightSelector />,
            <InputSeparator />,
            <FontSizeSelector />,
        ],
    },
    {
        key: 'text-typography',
        label: 'Typography',
        components: [<TextColor />, <TextAlignSelector />, <AdvancedTypography />],
    },
    {
        key: 'opacity',
        label: 'Opacity',
        components: [<Opacity />],
    },
];

const MUST_EXTEND_GROUPS = [
    {
        key: 'dimensions',
        label: 'Dimensions',
        components: [<Width />, <Height />],
    },
]

export const DivSelected = memo(({ availableWidth = 0 }: { availableWidth?: number }) => {
    const { visibleCount } = useMeasureGroup({ availableWidth, count: DIV_SELECTED_GROUPS.length});
    const { isOpen, onOpenChange } = useDropdownControl({
        id: 'div-selected-overflow-dropdown',
        isOverflow: true
    });

    const visibleGroups = DIV_SELECTED_GROUPS.slice(0, visibleCount);
    const overflowGroups = [...DIV_SELECTED_GROUPS.slice(visibleCount), ...MUST_EXTEND_GROUPS];

    return (
        <div className="flex items-center justify-center gap-0.5 w-full overflow-hidden">
            {visibleGroups.map((group, groupIdx) => (
                <React.Fragment key={group.key}>
                    {groupIdx > 0 && <InputSeparator />}
                    <div className="flex items-center justify-center gap-0.5">
                        {group.components.map((comp, idx) => (
                            <React.Fragment key={idx}>{comp}</React.Fragment>
                        ))}
                    </div>
                </React.Fragment>
            ))}
            <OverflowMenu
                isOpen={isOpen}
                onOpenChange={onOpenChange}
                overflowGroups={overflowGroups}
                visibleCount={visibleCount}
            />
        </div>
    );
});

```

## High-Level Overview

This file is located at `apps/web/client/src/app/project/[id]/_components/editor-bar/div-selected.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Dependencies/Imports

- `./dropdowns/border`
- `./dropdowns/border-color`
- `./dropdowns/color-background`
- `./dropdowns/display`
- `./dropdowns/height`
- `./dropdowns/margin`
- `./dropdowns/opacity`
- `./dropdowns/padding`
- `./dropdowns/radius`
- `./dropdowns/width`
- `./hooks/use-dropdown-manager`
- `./hooks/use-measure-group`
- `./overflow-menu`
- `./separator`
- `./text-inputs/font/font-family-selector`
- `./text-inputs/font/font-size`
- `./text-inputs/font/font-weight`
- `./text-inputs/text-color`
- `./text-inputs/text-align`
- `./inputs/input-image`

## Usage Examples

See the source code above for implementation details.

## Performance & Security Notes

- Review this file for any security-sensitive operations
- Check for proper input validation and error handling
- Ensure no hardcoded credentials or secrets

## Related Files

This file may interact with other files in the repository. See folder documentation for context.

## Tests

Check for corresponding test files in test directories.

---
*Documentation generated by Repo Book Generator v1.0.0*
