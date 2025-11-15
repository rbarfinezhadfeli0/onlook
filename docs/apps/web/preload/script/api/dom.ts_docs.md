# Documentation: dom.ts

## File Metadata
- **Path**: `apps/web/preload/script/api/dom.ts`
- **Type**: TypeScript
- **Size**: 4548 bytes
- **Lines**: 139

## Source Preview

```ts
import { EditorAttributes } from '@onlook/constants';
import type { LayerNode } from '@onlook/models';
import debounce from 'lodash/debounce';
import { isValidHtmlElement } from '../helpers/dom';
import { getInstanceId, getOid, getOrAssignDomId } from '../helpers/ids';
import { publishDomProcessed } from './events/publish';
import { getFrameId } from './state';

export interface ProcessDomResult {
    rootDomId: string;
    layerMap: Array<[string, LayerNode]>;
}

function processDomDebounced(root: HTMLElement = document.body): ProcessDomResult | null {
    const frameId = getFrameId();
    if (!frameId) {
        console.warn('frameView id not found, skipping dom processing');
        return null;
    }
    const layerMap = buildLayerTree(root);
    if (!layerMap) {
        console.warn('Error building layer tree, root element is null');
        return null;
    }

    const rootDomId = root.getAttribute(EditorAttributes.DATA_ONLOOK_DOM_ID);
    if (!rootDomId) {
        console.warn('Root dom id not found');
        return null;
    }
    const rootNode = layerMap.get(rootDomId);
    if (!rootNode) {
        console.warn('Root node not found');
        return null;
    }

    publishDomProcessed(layerMap, rootNode);
    return { rootDomId, layerMap: Array.from(layerMap.entries()) };
}

export const processDom = debounce(processDomDebounced, 500);

// Filter conditions for nodes to reject in layer tree
const FILTER_CONDITIONS = [
    (element: HTMLElement) => {
        const parent = element.parentElement;
        return parent && parent.tagName.toLowerCase() === 'svg';
    },
    (element: HTMLElement) => {
        return element.tagName.toLowerCase() === 'next-route-announcer';
    },
    (element: HTMLElement) => {
        return element.tagName.toLowerCase() === 'nextjs-portal';
    },
];

export function buildLayerTree(root: HTMLElement): Map<string, LayerNode> | null {
    if (!isValidHtmlElement(root)) {
        return null;
    }

    const layerMap = new Map<string, LayerNode>();
    const treeWalker = document.createTreeWalker(root, NodeFilter.SHOW_ELEMENT, {
        acceptNode: (node: Node) => {
            const element = node as HTMLElement;

            if (FILTER_CONDITIONS.some(condition => condition(element))) {
                return NodeFilter.FILTER_REJECT;
            }

            return isValidHtmlElement(element)
                ? NodeFilter.FILTER_ACCEPT
                : NodeFilter.FILTER_SKIP;
        },
    });

    // Process root node
    const rootLayerNode = processNode(root);
    rootLayerNode.children = [];
    layerMap.set(rootLayerNode.domId, rootLayerNode);

    let currentNode: Node | null = treeWalker.nextNode();

    while (currentNode) {
        const layerNode = processNode(currentNode as HTMLElement);
        layerNode.children = [];

        // Get parent's domId
        const parentElement = (currentNode as HTMLElement).parentElement;
        if (parentElement) {
            const parentDomId = parentElement.getAttribute(EditorAttributes.DATA_ONLOOK_DOM_ID);
            if (parentDomId) {
                layerNode.parent = parentDomId;

                // Add this node's domId to parent's children array
                const parentNode = layerMap.get(parentDomId);
                if (parentNode && parentNode.children) {
                    parentNode.children.push(layerNode.domId);
                }
            }
```

## Overview

File located at `apps/web/preload/script/api/dom.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
