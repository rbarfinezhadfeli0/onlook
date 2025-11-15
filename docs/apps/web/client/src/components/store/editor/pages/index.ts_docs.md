# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/pages/index.ts`
- **Type**: TypeScript
- **Size**: 9740 bytes
- **Lines**: 295

## Source Preview

```ts
import type { PageMetadata, PageNode } from '@onlook/models/pages';
import { makeAutoObservable } from 'mobx';
import type { EditorEngine } from '../engine';
import type { FrameData } from '../frames';
import {
    createPageInSandbox,
    deletePageInSandbox,
    doesRouteExist,
    duplicatePageInSandbox,
    normalizeRoute,
    renamePageInSandbox,
    scanPagesFromSandbox,
    updatePageMetadataInSandbox,
    validateNextJsRoute,
} from './helper';

export class PagesManager {
    private pages: PageNode[] = [];
    private activeRoutesByFrameId: Record<string, string> = {};
    private currentPath = '';
    private groupedRoutes = '';
    private _isScanning = false;

    constructor(private editorEngine: EditorEngine) {
        makeAutoObservable(this);
    }

    init() { }

    async scanPages() {
        try {
            if (this._isScanning) {
                return;
            }
            this._isScanning = true;
            const realPages = await scanPagesFromSandbox(this.editorEngine.activeSandbox);
            this.setPages(realPages);
            return;
        } catch (error) {
            console.error('Failed to scan pages from sandbox:', error);
            this.setPages([]);
        } finally {
            this._isScanning = false;
        }
    }


    get isScanning() {
        return this._isScanning;
    }

    get tree() {
        return this.pages;
    }

    get activeRoute(): string | undefined {
        const frame = this.getActiveFrame();
        return frame ? this.activeRoutesByFrameId[frame.frame.id] : undefined;
    }

    private getActiveFrame(): FrameData | undefined {
        if (!this.editorEngine?.frames) {
            return undefined;
        }
        return this.editorEngine.frames.selected[0] ?? this.editorEngine.frames.getAll()[0];
    }

    public isNodeActive(node: PageNode): boolean {
        const frameView = this.getActiveFrame();
        if (!frameView) {
            return false;
        }

        const activePath = this.activeRoute;
        if (!activePath) {
            return false;
        }

        const normalizedNodePath = node.path.replace(/\\/g, '/');
        const normalizedActivePath = activePath.replace(/\\/g, '/');

        const nodeSegments = normalizedNodePath.split('/').filter(Boolean);
        const activeSegments = normalizedActivePath.split('/').filter(Boolean);

        // Handle root path
        if (nodeSegments.length === 0 && activeSegments.length === 0) {
            return true;
        }
        if (nodeSegments.length !== activeSegments.length) {
            return false;
        }

        return nodeSegments.every((nodeSegment, index) => {
            const activeSegment = activeSegments[index];
            if (!activeSegment) {
                return false;
            }
            const isDynamic = nodeSegment.startsWith('[') && nodeSegment.endsWith(']');

            // For dynamic segments, just verify the active segment exists
```

## Overview

File located at `apps/web/client/src/components/store/editor/pages/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
