# img-fit.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/dropdowns/img-fit.tsx`
- **Extension**: .tsx
- **Size**: 4,107 characters, 247 words, 92 lines
- **Language**: typescript

## Original Source

```typescript
'use client';

import { useEditorEngine } from '@/components/store/editor';
import { Button } from '@onlook/ui/button';
import { DropdownMenu, DropdownMenuContent, DropdownMenuTrigger } from '@onlook/ui/dropdown-menu';
import { Icons } from '@onlook/ui/icons';
import { useEffect, useState } from 'react';
import { useDropdownControl } from '../hooks/use-dropdown-manager';
import { HoverOnlyTooltip } from '../hover-tooltip';
import { ToolbarButton } from '../toolbar-button';

type ObjectFitValue = 'fill' | 'contain' | 'cover' | 'none' | 'scale-down';

export const ImgFit = () => {
    const editorEngine = useEditorEngine();
    const { isOpen, onOpenChange } = useDropdownControl({ 
        id: 'img-fit-dropdown' 
    });
    
    const [objectFit, setObjectFit] = useState<ObjectFitValue>(
        (editorEngine.style.selectedStyle?.styles.computed.objectFit as ObjectFitValue) ?? 'fill',
    );

    useEffect(() => {
        setObjectFit(
            (editorEngine.style.selectedStyle?.styles.computed.objectFit as ObjectFitValue) ??
            'fill',
        );
    }, [editorEngine.style.selectedStyle?.styles.computed.objectFit]);

    const handleFitChange = (newFit: ObjectFitValue) => {
        setObjectFit(newFit);
        editorEngine.style.update('objectFit', newFit);
    };

    return (
        <DropdownMenu modal={false}>
            <DropdownMenuTrigger asChild>
                <ToolbarButton
                    isOpen={isOpen}
                    className="flex items-center gap-2 px-3"
                    >
                        <Icons.Image className="h-4 w-4 min-h-4 min-w-4" />
                        <span className="text-sm">
                            {objectFit === 'cover'
                                ? 'Cover'
                                : objectFit === 'contain'
                                    ? 'Contain'
                                    : 'Fill'}
                        </span>
                </ToolbarButton>
            </DropdownMenuTrigger>
            <DropdownMenuContent align="start" className="min-w-[120px] mt-2 p-1 rounded-lg">
                <div className="p-2 space-y-2">
                    <div className="space-y-1">
                        <span className="text-sm text-muted-foreground">Type</span>
                        <div className="flex gap-1">
                            <button
                                onClick={() => handleFitChange('cover')}
                                className={`flex-1 text-sm px-3 py-1 rounded-md ${objectFit === 'cover'
                                        ? 'bg-background-tertiary/20 text-white'
                                        : 'text-muted-foreground hover:bg-background-tertiary/10'
                                    }`}
                            >
                                Cover
                            </button>
                            <button
                                onClick={() => handleFitChange('contain')}
                                className={`flex-1 text-sm px-3 py-1 rounded-md ${objectFit === 'contain'
                                        ? 'bg-background-tertiary/20 text-white'
                                        : 'text-muted-foreground hover:bg-background-tertiary/10'
                                    }`}
                            >
                                Contain
                            </button>
                            <button
                                onClick={() => handleFitChange('fill')}
                                className={`flex-1 text-sm px-3 py-1 rounded-md ${objectFit === 'fill'
                                        ? 'bg-background-tertiary/20 text-white'
                                        : 'text-muted-foreground hover:bg-background-tertiary/10'
                                    }`}
                            >
                                Fill
                            </button>
                        </div>
                    </div>
                </div>
            </DropdownMenuContent>
        </DropdownMenu>
    );
};

```

## High-Level Overview

This file is located at `apps/web/client/src/app/project/[id]/_components/editor-bar/dropdowns/img-fit.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `ImgFit`
- `handleFitChange`

### Dependencies/Imports

- `@/components/store/editor`
- `@onlook/ui/button`
- `@onlook/ui/dropdown-menu`
- `@onlook/ui/icons`
- `react`
- `../hooks/use-dropdown-manager`
- `../hover-tooltip`
- `../toolbar-button`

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
