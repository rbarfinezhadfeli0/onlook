# index.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/brand-tab/index.tsx`
- **Extension**: .tsx
- **Size**: 5,394 characters, 431 words, 126 lines
- **Language**: typescript

## Original Source

```typescript
import { useEditorEngine } from '@/components/store/editor';
import { BrandTabValue } from '@onlook/models';
import { Button } from '@onlook/ui/button';
import { observer } from 'mobx-react-lite';
import { useEffect, useState } from 'react';
import ColorPanel from './color-panel';
import FontPanel from './font-panel';
import SystemFont from './font-panel/system-font';

interface ColorSquareProps {
    color: string;
}

const ColorSquare = ({ color }: ColorSquareProps) => (
    <div
        className="w-full aspect-square cursor-pointer"
        style={{ backgroundColor: color }}
    />
);

export const BrandTab = observer(() => {
    const editorEngine = useEditorEngine();
    const [brandColors, setBrandColors] = useState<string[]>([]);

    // Get project brand colors
    useEffect(() => {
        const loadBrandColors = async () => {
            await editorEngine.theme.scanConfig();
            const { colorGroups, colorDefaults } = editorEngine.theme;

            // Extract color-500 variants from project colors
            const projectColors: string[] = [];

            // Add colors from custom color groups (user-defined in Tailwind config)
            Object.values(colorGroups).forEach(group => {
                group.forEach(color => {
                    // Get the default/500 color from each custom color group
                    if (color.name === '500' || color.name === 'default' || color.name === 'DEFAULT') {
                        projectColors.push(color.lightColor);
                    }
                });
            });

            // Add colors from default color groups (standard Tailwind colors)
            Object.values(colorDefaults).forEach(group => {
                group.forEach(color => {
                    // Get the default/500 color from each default color group
                    if (color.name === '500' || color.name === 'default' || color.name === 'DEFAULT') {
                        projectColors.push(color.lightColor);
                    }
                });
            });

            setBrandColors(projectColors);
        };

        loadBrandColors();
    }, [editorEngine.theme]);

    // If color panel is visible, show it instead of the main content
    if (editorEngine.state.brandTab === BrandTabValue.COLORS) {
        return <ColorPanel />;
    }

    // If font panel is visible, show it instead of the main content
    if (editorEngine.state.brandTab === BrandTabValue.FONTS) {
        return <FontPanel />;
    }

    return (
        <div className="flex flex-col h-full text-xs text-active flex-grow w-full p-0">
            {/* Brand Palette Section */}
            <div className="flex flex-col gap-3 px-4 pt-4 pb-6 border-b border-border">
                <div className="flex flex-col gap-2">
                    <div className="flex justify-between items-center">
                        <span className="text-sm">Brand Colors</span>
                    </div>

                    <div
                        className="grid grid-cols-12 gap-0 rounded-lg overflow-hidden h-[40px] max-h-[40px] bg-background-onlook border-[0.5px] border-white/50 hover:border-[0.5px] hover:border-white cursor-pointer hover:border-transparent transition-all duration-200"
                        onClick={() => (editorEngine.state.brandTab = BrandTabValue.COLORS)}
                    >
                        {brandColors.length > 0 ? (
                            brandColors.map((color, index) => (
                                <ColorSquare key={`brand-color-${index}`} color={color} />
                            ))
                        ) : (
                            Array.from({ length: 12 }, (_, index) => (
                                <div
                                    key={`loading-color-${index}`}
                                    className="w-full h-full bg-gradient-to-r from-gray-300 via-gray-400 to-gray-300 bg-[length:200%_100%] animate-shimmer"
                                />
                            ))
                        )}
                    </div>
                </div>

                <Button
                    variant="ghost"
                    className="w-full h-10 text-sm text-muted-foreground hover:text-foreground bg-background-secondary hover:bg-background-secondary/70 rounded-lg border border-white/5"
                    onClick={() => (editorEngine.state.brandTab = BrandTabValue.COLORS)}
                >
                    Manage brand colors
                </Button>
            </div>

            {/* Site Fonts Section */}
            <div className="flex flex-col gap-1.5 px-4 pt-5 pb-6">
                <div className="flex flex-col">
                    <div className="flex justify-between items-center">
                        <span className="text-sm">Site Fonts</span>
                    </div>
                    <SystemFont />
                </div>
                <Button
                    variant="ghost"
                    className="w-full h-10 text-sm text-muted-foreground hover:text-foreground bg-background-secondary hover:bg-background-secondary/70 rounded-lg border border-white/5"
                    onClick={() => (editorEngine.state.brandTab = BrandTabValue.FONTS)}
                >
                    Manage site fonts
                </Button>
            </div>
        </div>
    );
});

```

## High-Level Overview

This file is located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/brand-tab/index.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `ColorSquare`
- `loadBrandColors`

### Dependencies/Imports

- `@/components/store/editor`
- `@onlook/models`
- `@onlook/ui/button`
- `mobx-react-lite`
- `react`
- `./color-panel`
- `./font-panel`
- `./font-panel/system-font`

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
