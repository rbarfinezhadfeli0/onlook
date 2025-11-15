# Documentation: navigation.test.ts

## File Metadata
- **Path**: `apps/web/client/test/frame/navigation.test.ts`
- **Type**: TypeScript
- **Size**: 9146 bytes
- **Lines**: 213

## Source Preview

```ts
import { FrameNavigationManager } from '../../src/components/store/editor/frames/index';

describe('FrameNavigationManager', () => {
    let navigationManager: FrameNavigationManager;
    const testFrameId = 'test-frame-1';

    beforeEach(() => {
        navigationManager = new FrameNavigationManager();
    });

    describe('addToHistory', () => {
        it('should initialize history for new frame', () => {
            navigationManager.addToHistory(testFrameId, '/page1');

            expect(navigationManager.getNavigationHistory(testFrameId)).toEqual(['/page1']);
            expect(navigationManager.getCurrentHistoryIndex(testFrameId)).toBe(0);
        });

        it('should add multiple pages to history', () => {
            navigationManager.addToHistory(testFrameId, '/page1');
            navigationManager.addToHistory(testFrameId, '/page2');
            navigationManager.addToHistory(testFrameId, '/page3');

            expect(navigationManager.getNavigationHistory(testFrameId)).toEqual([
                '/page1',
                '/page2',
                '/page3',
            ]);
            expect(navigationManager.getCurrentHistoryIndex(testFrameId)).toBe(2);
        });

        it('should not add duplicate consecutive pages', () => {
            navigationManager.addToHistory(testFrameId, '/page1');
            navigationManager.addToHistory(testFrameId, '/page1');

            expect(navigationManager.getNavigationHistory(testFrameId)).toEqual(['/page1']);
            expect(navigationManager.getCurrentHistoryIndex(testFrameId)).toBe(0);
        });

        it('should not add duplicate consecutive pages when they are different', () => {
            navigationManager.addToHistory(testFrameId, '/page1');
            navigationManager.addToHistory(testFrameId, '/page1');
            navigationManager.addToHistory(testFrameId, '/page2');
            navigationManager.addToHistory(testFrameId, '/page2');

            expect(navigationManager.getNavigationHistory(testFrameId)).toEqual(['/page1', '/page2']);
            expect(navigationManager.getCurrentHistoryIndex(testFrameId)).toBe(1);
        });

        it('should not add duplicate page when it matches top of stack', () => {
            navigationManager.addToHistory(testFrameId, '/page1');
            navigationManager.addToHistory(testFrameId, '/page1');
            navigationManager.addToHistory(testFrameId, '/page2');
            navigationManager.addToHistory(testFrameId, '/page2');
            navigationManager.addToHistory(testFrameId, '/page1');

            expect(navigationManager.getNavigationHistory(testFrameId)).toEqual([
                '/page1',
                '/page2',
                '/page1'
            ]);
            expect(navigationManager.getCurrentHistoryIndex(testFrameId)).toBe(2);
        });
    });

    describe('canGoBack', () => {
        it('should return false for empty history', () => {
            expect(navigationManager.canGoBack(testFrameId)).toBe(false);
        });

        it('should return false for single page', () => {
            navigationManager.addToHistory(testFrameId, '/page1');
            expect(navigationManager.canGoBack(testFrameId)).toBe(false);
        });

        it('should return true when multiple pages exist', () => {
            navigationManager.addToHistory(testFrameId, '/page1');
            navigationManager.addToHistory(testFrameId, '/page2');
            expect(navigationManager.canGoBack(testFrameId)).toBe(true);
        });
    });

    describe('canGoForward', () => {
        it('should return false for empty history', () => {
            expect(navigationManager.canGoForward(testFrameId)).toBe(false);
        });

        it('should return false when at end of history', () => {
            navigationManager.addToHistory(testFrameId, '/page1');
            navigationManager.addToHistory(testFrameId, '/page2');
            expect(navigationManager.canGoForward(testFrameId)).toBe(false);
        });

        it('should return true when not at end of history', () => {
            navigationManager.addToHistory(testFrameId, '/page1');
            navigationManager.addToHistory(testFrameId, '/page2');
            navigationManager.goBack(testFrameId);
            expect(navigationManager.canGoForward(testFrameId)).toBe(true);
        });
    });
```

## Overview

File located at `apps/web/client/test/frame/navigation.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
