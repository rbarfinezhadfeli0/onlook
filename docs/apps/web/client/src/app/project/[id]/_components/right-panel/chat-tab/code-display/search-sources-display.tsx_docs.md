# search-sources-display.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/code-display/search-sources-display.tsx`
- **Extension**: .tsx
- **Size**: 4,156 characters, 217 words, 86 lines
- **Language**: typescript

## Original Source

```typescript
import { Collapsible, CollapsibleContent, CollapsibleTrigger } from '@onlook/ui/collapsible';
import { Icons } from '@onlook/ui/icons';
import { cn } from '@onlook/ui/utils';
import { observer } from 'mobx-react-lite';
import { AnimatePresence, motion } from 'motion/react';
import { useState } from 'react';

interface SearchResult {
    title: string;
    url: string;
}

interface SearchSourcesDisplayProps {
    query: string;
    results: SearchResult[];
}

export const SearchSourcesDisplay = observer(({
    query,
    results,
}: SearchSourcesDisplayProps) => {
    const [isOpen, setIsOpen] = useState(false);

    return (
        <div className="overflow-hidden">
            <Collapsible open={isOpen} onOpenChange={setIsOpen}>
                <CollapsibleTrigger asChild>
                    <div className="flex items-center p-1 cursor-pointer gap-2 text-sm text-foreground-secondary">
                        <Icons.ChevronDown
                            className={cn(
                                "min-w-4 h-4 w-4 text-foreground-tertiary transition-transform duration-200",
                                isOpen && "rotate-180"
                            )}
                        />
                        <div className="flex flex-col">
                            <span>Searched web</span>
                            <span className="text-foreground-tertiary text-xs truncate">
                                {query}
                            </span>
                        </div>
                    </div>
                </CollapsibleTrigger>
                <AnimatePresence>
                    {isOpen && (
                        <CollapsibleContent asChild>
                            <motion.div
                                initial={{ height: 0, opacity: 0 }}
                                animate={{ height: 'auto', opacity: 1 }}
                                exit={{ height: 0, opacity: 0 }}
                                transition={{
                                    height: { duration: 0.2 },
                                    opacity: { duration: 0.15 }
                                }}
                                className="overflow-hidden"
                            >
                                <div>
                                    <div className="px-2 py-1">
                                        {results.map((result, index) => (
                                            <div key={index} className="group/source">
                                                <a
                                                    href={result.url}
                                                    target="_blank"
                                                    rel="noopener noreferrer"
                                                    className="block px-2 py-1 rounded hover:bg-background-secondary/50 transition-colors"
                                                >
                                                    <div className="flex items-center text-xs">
                                                        <span className="text-foreground-secondary hover:text-foreground font-medium truncate flex-shrink-0" style={{ minWidth: '120px', maxWidth: '70%' }}>
                                                            {result.title}
                                                        </span>
                                                        <span className="pl-1 text-foreground-tertiary truncate flex-1 min-w-0">
                                                            {result.url}
                                                        </span>
                                                    </div>
                                                </a>
                                            </div>
                                        ))}
                                    </div>
                                </div>
                            </motion.div>
                        </CollapsibleContent>
                    )}
                </AnimatePresence>
            </Collapsible>
        </div>
    );
});
```

## High-Level Overview

This file is located at `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/code-display/search-sources-display.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Dependencies/Imports

- `@onlook/ui/collapsible`
- `@onlook/ui/icons`
- `@onlook/ui/utils`
- `mobx-react-lite`
- `motion/react`
- `react`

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
