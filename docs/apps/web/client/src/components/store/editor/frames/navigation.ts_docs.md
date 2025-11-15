# navigation.ts

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/components/store/editor/frames/navigation.ts`
- **Extension**: .ts
- **Size**: 4,267 characters, 341 words, 133 lines
- **Language**: typescript

## Original Source

```typescript
import { makeAutoObservable } from 'mobx';

export interface NavigationObject {
    history: string[];
    currentIndex: number;
}

export class FrameNavigationManager {
    private frameIdToNavigationObject = new Map<string, NavigationObject>();
    private maxHistorySize = 50;

    constructor() {
        makeAutoObservable(this);
    }

    registerFrame(frameId: string, framePathname: string): void {
        if (this.getNavigationHistory(frameId).length === 0) {
            this.addToHistory(frameId, framePathname);
        }
    }

    canGoBack(frameId: string): boolean {
        const navigationObject = this.frameIdToNavigationObject.get(frameId);
        if (!navigationObject) {
            return false;
        }
        return navigationObject.currentIndex > 0;
    }

    canGoForward(frameId: string): boolean {
        const navigationObject = this.frameIdToNavigationObject.get(frameId);
        if (!navigationObject) {
            return false;
        }
        return navigationObject.currentIndex < navigationObject.history.length - 1;
    }

    getHistoryLength(frameId: string): number {
        const navigationObject = this.frameIdToNavigationObject.get(frameId);
        return navigationObject ? navigationObject.history.length : 0;
    }

    getCurrentHistoryIndex(frameId: string): number {
        const navigationObject = this.frameIdToNavigationObject.get(frameId);
        return navigationObject ? navigationObject.currentIndex : -1;
    }

    getNavigationHistory(frameId: string): string[] {
        const navigationObject = this.frameIdToNavigationObject.get(frameId);
        return navigationObject ? navigationObject.history : [];
    }

    addToHistory(frameId: string, path: string): void {
        const navigationObject = this.frameIdToNavigationObject.get(frameId) ?? {
            history: [],
            currentIndex: 0,
        };

        if (navigationObject.history[navigationObject.currentIndex] === path) {
            return;
        }

        // Remove forward history if we're not at the end
        if (navigationObject.currentIndex < navigationObject.history.length - 1) {
            navigationObject.history = navigationObject.history.slice(0, navigationObject.currentIndex + 1);
        }

        // Add new path to history if it's not the same as the previous path
        navigationObject.history.push(path);
        navigationObject.currentIndex = navigationObject.history.length - 1;

        // Trim history if it exceeds max size
        if (navigationObject.history.length > this.maxHistorySize) {
            navigationObject.history = navigationObject.history.slice(-this.maxHistorySize);
            navigationObject.currentIndex = navigationObject.history.length - 1;
        }

        this.frameIdToNavigationObject.set(frameId, navigationObject);
    }

    goBack(frameId: string): string | null {
        if (!this.canGoBack(frameId)) {
            return null;
        }

        const navigationObject = this.frameIdToNavigationObject.get(frameId);
        if (!navigationObject) {
            return null;
        }

        const previousIndex = navigationObject.currentIndex - 1;

        if (previousIndex < 0 || previousIndex >= navigationObject.history.length) {
            return null;
        }

        navigationObject.currentIndex = previousIndex;
        return navigationObject.history[previousIndex] ?? null;
    }

    goForward(frameId: string): string | null {
        if (!this.canGoForward(frameId)) {
            return null;
        }

        const navigationObject = this.frameIdToNavigationObject.get(frameId);
        if (!navigationObject) {
            return null;
        }

        const nextIndex = navigationObject.currentIndex + 1;

        if (nextIndex < 0 || nextIndex >= navigationObject.history.length) {
            return null;
        }

        navigationObject.currentIndex = nextIndex;
        return navigationObject.history[nextIndex] ?? null;
    }

    clearHistory(frameId: string): void {
        this.frameIdToNavigationObject.delete(frameId);
    }

    clearAllHistory(): void {
        this.frameIdToNavigationObject.clear();
    }

    removeFrame(frameId: string): void {
        this.clearHistory(frameId);
    }
}

```

## High-Level Overview

This file is located at `apps/web/client/src/components/store/editor/frames/navigation.ts` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Classes

- `FrameNavigationManager`

### Dependencies/Imports

- `mobx`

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
