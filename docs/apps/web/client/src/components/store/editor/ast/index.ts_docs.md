# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/ast/index.ts`
- **Type**: TypeScript
- **Size**: 7109 bytes
- **Lines**: 203

## Source Preview

```ts
import type { JsxElementMetadata } from '@onlook/file-system';
import type { LayerNode } from '@onlook/models';
import { getTemplateNodeChild } from '@onlook/parser';
import { makeAutoObservable } from 'mobx';
import type { BranchData } from '../branch/manager';
import type { EditorEngine } from '../engine';
import { LayersManager } from './layers';

export class AstManager {
    private layersManager: LayersManager;

    constructor(private editorEngine: EditorEngine) {
        this.layersManager = new LayersManager(editorEngine);
        makeAutoObservable(this);
    }

    get mappings() {
        return this.layersManager;
    }

    setMapRoot(frameId: string, rootNode: LayerNode, layerMap: Map<string, LayerNode>) {
        this.mappings.setMetadata(frameId, rootNode, layerMap);
        this.processNode(frameId, rootNode);
    }

    updateMap(frameId: string, newMap: Map<string, LayerNode>, domId: string | null) {
        this.mappings.addNewMapping(frameId, newMap);
        const node = domId ? this.mappings.getLayerNode(frameId, domId) : null;
        if (!node) {
            console.warn('Failed to replaceElement: Node not found');
            return;
        }
        this.processNode(frameId, node);
    }

    processNode(frameId: string, node: LayerNode) {
        this.dfs(frameId, node, (n) => {
            this.processNodeForMap(frameId, n);
        });
    }

    dfs(frameId: string, root: LayerNode, callback: (node: LayerNode) => void) {
        const stack = [root];
        while (stack.length > 0) {
            const node = stack.pop();
            if (!node) {
                continue;
            }
            callback(node);
            if (node.children) {
                for (let i = node.children.length - 1; i >= 0; i--) {
                    const childLayerNode = this.mappings.getLayerNode(
                        frameId,
                        node.children[i] ?? '',
                    );
                    if (childLayerNode) {
                        stack.push(childLayerNode);
                    }
                }
            }
        }
    }

    private async processNodeForMap(frameId: string, node: LayerNode) {
        if (!node.oid) {
            console.warn('Failed to processNodeForMap: No oid found');
            return;
        }

        const frameData = this.editorEngine.frames.get(frameId);
        if (!frameData) {
            console.warn(`Failed to processNodeForMap: Frame data not found for frameId: ${frameId}`);
            return;
        }

        const branchData = this.editorEngine.branches.getBranchDataById(frameData.frame.branchId);
        if (!branchData) {
            console.warn(`Failed to processNodeForMap: Branch data not found for branchId: ${frameData.frame.branchId}`);
            return;
        }

        const metadata = await branchData.codeEditor.getJsxElementMetadata(node.oid);
        if (!metadata) {
            console.warn('Failed to processNodeForMap: Metadata not found');
            return;
        }

        // Check if node needs type assignment
        const hasSpecialType = metadata.dynamicType || metadata.coreElementType;
        if (!hasSpecialType) {
            void this.findNodeInstance(frameId, node, node, metadata, branchData);
            return;
        }

        // Always update node types based on metadata
        node.dynamicType = metadata.dynamicType || null;
        node.coreElementType = metadata.coreElementType || null;

        if (frameData.view) {
            frameData.view.setElementType(
```

## Overview

File located at `apps/web/client/src/components/store/editor/ast/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
