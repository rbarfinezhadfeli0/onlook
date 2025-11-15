# use-panel-measure.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/project/[id]/_hooks/use-panel-measure.tsx`
- **Extension**: .tsx
- **Size**: 4,512 characters, 370 words, 123 lines
- **Language**: typescript

## Original Source

```typescript
'use client';

import { useCallback, useEffect, useRef, useState } from 'react';

export const usePanelMeasurements = (
    leftPanelRef: React.RefObject<HTMLDivElement | null>,
    rightPanelRef: React.RefObject<HTMLDivElement | null>
) => {
    const [toolbarLeft, setToolbarLeft] = useState<number>(0);
    const [toolbarRight, setToolbarRight] = useState<number>(0);
    const [editorBarAvailableWidth, setEditorBarAvailableWidth] = useState<number>(0);

    // Use refs to store current values to avoid effect re-initialization
    const toolbarLeftRef = useRef<number>(0);
    const toolbarRightRef = useRef<number>(0);

    const measure = useCallback(() => {
        const left = leftPanelRef.current?.getBoundingClientRect().right ?? 0;
        const right =
            window.innerWidth -
            (rightPanelRef.current?.getBoundingClientRect().left ?? window.innerWidth);

        // Update refs immediately
        toolbarLeftRef.current = left;
        toolbarRightRef.current = right;

        // Update state to trigger re-renders
        setToolbarLeft(left);
        setToolbarRight(right);
        setEditorBarAvailableWidth(window.innerWidth - left - right);
    }, [leftPanelRef, rightPanelRef]);

    useEffect(() => {
        // Initial measurement
        measure();

        // Measure after DOM paint
        const rafId = requestAnimationFrame(measure);

        // Window resize listener
        const handleResize = () => measure();
        window.addEventListener('resize', handleResize);

        // ResizeObservers for panels - observe both the panels and their children
        const observers: ResizeObserver[] = [];

        const createObserver = (element: HTMLElement) => {
            const observer = new ResizeObserver(() => {
                // Use requestAnimationFrame to debounce rapid changes
                requestAnimationFrame(measure);
            });
            observer.observe(element);

            // Also observe all child elements that might affect width
            const children = element.querySelectorAll('*');
            children.forEach(child => {
                if (child instanceof HTMLElement) {
                    observer.observe(child);
                }
            });

            return observer;
        };

        if (leftPanelRef.current) {
            const leftObserver = createObserver(leftPanelRef.current);
            observers.push(leftObserver);
        }

        if (rightPanelRef.current) {
            const rightObserver = createObserver(rightPanelRef.current);
            observers.push(rightObserver);
        }

        // Polling fallback to catch any missed changes
        const pollInterval = setInterval(() => {
            const currentLeft = leftPanelRef.current?.getBoundingClientRect().right ?? 0;
            const currentRight = window.innerWidth - (rightPanelRef.current?.getBoundingClientRect().left ?? window.innerWidth);

            // Use refs for comparison to avoid dependency on state values
            if (Math.abs(currentLeft - toolbarLeftRef.current) > 1 || Math.abs(currentRight - toolbarRightRef.current) > 1) {
                measure();
            }
        }, 100);

        // MutationObserver to detect DOM changes that might affect panel width
        const mutationObservers: MutationObserver[] = [];

        const createMutationObserver = (element: HTMLElement) => {
            const observer = new MutationObserver(() => {
                requestAnimationFrame(measure);
            });

            observer.observe(element, {
                childList: true,
                subtree: true,
                attributes: true,
                attributeFilter: ['class', 'style', 'width']
            });

            return observer;
        };

        if (leftPanelRef.current) {
            mutationObservers.push(createMutationObserver(leftPanelRef.current));
        }

        if (rightPanelRef.current) {
            mutationObservers.push(createMutationObserver(rightPanelRef.current));
        }

        return () => {
            cancelAnimationFrame(rafId);
            window.removeEventListener('resize', handleResize);
            observers.forEach(observer => observer.disconnect());
            mutationObservers.forEach(observer => observer.disconnect());
            clearInterval(pollInterval);
        };
    }, [measure]); // Only depend on measure callback, not the state values

    return { toolbarLeft, toolbarRight, editorBarAvailableWidth };
};

```

## High-Level Overview

This file is located at `apps/web/client/src/app/project/[id]/_hooks/use-panel-measure.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `usePanelMeasurements`
- `handleResize`
- `createObserver`
- `createMutationObserver`

### Dependencies/Imports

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
