# use-code-navigation.ts

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/hooks/use-code-navigation.ts`
- **Extension**: .ts
- **Size**: 4,952 characters, 339 words, 111 lines
- **Language**: typescript

## Original Source

```typescript
'use client';

import { useEditorEngine } from '@/components/store/editor';
import type { CodeNavigationTarget } from '@onlook/models';
import { pathsEqual } from '@onlook/utility';
import { reaction } from 'mobx';
import { useEffect, useRef, useState } from 'react';

const isNavigationTargetEqual = (navigationTarget1: CodeNavigationTarget | null, navigationTarget2: CodeNavigationTarget | null) => {
    if (!navigationTarget1 || !navigationTarget2) {
        return false;
    }
    return pathsEqual(navigationTarget1.filePath, navigationTarget2.filePath)
        && navigationTarget1.range.start.line === navigationTarget2.range.start.line
        && navigationTarget1.range.start.column === navigationTarget2.range.start.column
        && navigationTarget1.range.end.line === navigationTarget2.range.end.line
        && navigationTarget1.range.end.column === navigationTarget2.range.end.column;
}

export function useCodeNavigation() {
    const editorEngine = useEditorEngine();
    const savedNavigationTarget = useRef<CodeNavigationTarget | null>(null);
    const [navigationTarget, setNavigationTarget] = useState<CodeNavigationTarget | null>(null);
    const lastSelected = useRef(editorEngine.elements.selected);
    const lastOverride = useRef(editorEngine.ide.codeNavigationOverride);

    useEffect(() => {
        const disposer = reaction(
            () => ({
                selected: editorEngine.elements.selected,
                override: editorEngine.ide.codeNavigationOverride
            }),
            async ({ selected: selectedElements, override }) => {
                const selectionChanged = selectedElements !== lastSelected.current;
                const overrideChanged = override !== lastOverride.current;
                
                lastSelected.current = selectedElements;
                lastOverride.current = override;

                // If override changed most recently, use it
                if (overrideChanged && override) {
                    if (isNavigationTargetEqual(override, savedNavigationTarget.current)) {
                        return;
                    }
                    savedNavigationTarget.current = override;
                    setNavigationTarget(override);
                    return;
                }

                // If selection changed most recently (or override was cleared), process selection
                if (selectionChanged || (overrideChanged && !override)) {
                    const [selectedElement] = selectedElements;

                    if (!selectedElement) {
                        setNavigationTarget(null);
                        return;
                    }

                    const oid = selectedElement.instanceId ?? selectedElement.oid;
                    if (!oid) {
                        console.warn('[CodeNavigation] No OID found for selected element');
                        return;
                    }

                    try {
                        const branchData = editorEngine.branches.getBranchDataById(selectedElement.branchId);
                        if (!branchData) {
                            console.warn(`[CodeNavigation] No branch data found for branchId: ${selectedElement.branchId}`);
                            return;
                        }

                        const metadata = await branchData.codeEditor.getJsxElementMetadata(oid);
                        if (!metadata) {
                            console.warn(`[CodeNavigation] No metadata found for OID: ${oid}`);
                            return;
                        }

                        const startLine = metadata.startTag.start.line;
                        const startColumn = metadata.startTag.start.column;

                        const endTag = metadata.endTag || metadata.startTag;
                        const endLine = endTag.end.line;
                        const endColumn = endTag.end.column;

                        const target: CodeNavigationTarget = {
                            filePath: metadata.path,
                            range: {
                                start: { line: startLine, column: startColumn },
                                end: { line: endLine, column: endColumn }
                            }
                        };

                        if (isNavigationTargetEqual(target, savedNavigationTarget.current)) {
                            return;
                        }
                        savedNavigationTarget.current = target;
                        setNavigationTarget(target);
                    } catch (error) {
                        console.error('[CodeNavigation] Error getting element metadata:', error);
                        setNavigationTarget(null);
                    }
                }
            },
            { fireImmediately: true }
        );

        return () => disposer();
    }, []);

    return navigationTarget;
}
```

## High-Level Overview

This file is located at `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/hooks/use-code-navigation.ts` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `isNavigationTargetEqual`
- `useCodeNavigation`

### Dependencies/Imports

- `@/components/store/editor`
- `@onlook/utility`
- `mobx`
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
