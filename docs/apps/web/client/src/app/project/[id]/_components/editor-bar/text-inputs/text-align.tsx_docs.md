# text-align.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/text-inputs/text-align.tsx`
- **Extension**: .tsx
- **Size**: 3,771 characters, 236 words, 80 lines
- **Language**: typescript

## Original Source

```typescript
'use client';

import { Button } from '@onlook/ui/button';
import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuItem,
    DropdownMenuTrigger,
} from '@onlook/ui/dropdown-menu';
import { Icons } from '@onlook/ui/icons';
import { observer } from 'mobx-react-lite';
import { useTextControl, type TextAlign } from '../hooks/use-text-control';
import { useDropdownControl } from '../hooks/use-dropdown-manager';
import { HoverOnlyTooltip } from '../hover-tooltip';
import { ToolbarButton } from '../toolbar-button';

export const TextAlignSelector = observer(
    () => {
        const { handleTextAlignChange, textState } = useTextControl();
        const { isOpen, onOpenChange } = useDropdownControl({ 
            id: 'text-align-dropdown' 
        });
        
        return (
            <DropdownMenu open={isOpen} onOpenChange={onOpenChange} modal={false}>
                <HoverOnlyTooltip
                    content="Text Align"
                    side="bottom"
                    className="mt-1"
                    hideArrow
                    disabled={isOpen}
                >
                    <DropdownMenuTrigger asChild>
                        <ToolbarButton
                            isOpen={isOpen}
                            className="flex items-center justify-center gap-2 px-2 min-w-9"
                        >
                            {(() => {
                                switch (textState.textAlign) {
                                    case 'center':
                                        return <Icons.TextAlignCenter className="h-4 w-4" />;
                                    case 'right':
                                        return <Icons.TextAlignRight className="h-4 w-4" />;
                                    case 'justify':
                                        return <Icons.TextAlignJustified className="h-4 w-4" />;
                                    case 'left':
                                    default:
                                        return <Icons.TextAlignLeft className="h-4 w-4" />;
                                }
                            })()}
                        </ToolbarButton>
                    </DropdownMenuTrigger>
                </HoverOnlyTooltip>
                <DropdownMenuContent
                    align="center"
                    className="mt-1 flex min-w-fit gap-1 rounded-lg p-1"
                >
                    {[
                        { value: 'left' as TextAlign, icon: Icons.TextAlignLeft },
                        { value: 'center' as TextAlign, icon: Icons.TextAlignCenter },
                        { value: 'right' as TextAlign, icon: Icons.TextAlignRight },
                        { value: 'justify' as TextAlign, icon: Icons.TextAlignJustified },
                    ].map(({ value, icon: Icon }) => (
                        <DropdownMenuItem
                            key={value}
                            onClick={() => handleTextAlignChange(value)}
                            className={`text-muted-foreground data-[highlighted]:bg-background-tertiary/10 border-border/0 data-[highlighted]:border-border rounded-md border px-2 py-1.5 data-[highlighted]:text-foreground cursor-pointer transition-colors duration-150 hover:bg-background-tertiary/20 hover:text-foreground ${textState.textAlign === value
                                ? 'bg-background-tertiary/20 border-border border text-white'
                                : ''
                                }`}
                        >
                            <Icon className="h-4 w-4" />
                        </DropdownMenuItem>
                    ))}
                </DropdownMenuContent>
            </DropdownMenu>
        )
    }
);

```

## High-Level Overview

This file is located at `apps/web/client/src/app/project/[id]/_components/editor-bar/text-inputs/text-align.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Dependencies/Imports

- `@onlook/ui/button`
- `@onlook/ui/dropdown-menu`
- `@onlook/ui/icons`
- `mobx-react-lite`
- `../hooks/use-text-control`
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
