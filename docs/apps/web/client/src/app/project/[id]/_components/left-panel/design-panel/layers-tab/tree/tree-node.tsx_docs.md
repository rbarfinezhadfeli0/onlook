# Documentation: tree-node.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/layers-tab/tree/tree-node.tsx`
- **Type**: TypeScript
- **Size**: 18488 bytes
- **Lines**: 380

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { MouseAction } from '@onlook/models/editor';
import type { DomElement, LayerNode } from '@onlook/models/element';
import { Icons } from '@onlook/ui/icons';
import { NodeIcon } from '@onlook/ui/node-icon';
import { Tooltip, TooltipContent, TooltipPortal, TooltipTrigger } from '@onlook/ui/tooltip';
import { cn } from '@onlook/ui/utils';
import { observer } from 'mobx-react-lite';
import { motion } from 'motion/react';
import { memo, useCallback, useMemo, useRef } from 'react';
import type { NodeApi } from 'react-arborist';

const isComponentAncestor = (node: NodeApi<LayerNode>): boolean => {
    if (!node) {
        return false;
    }
    if (node.data.instanceId) {
        return true;
    }
    return node.parent ? isComponentAncestor(node.parent) : false;
};

const parentSelected = (node: NodeApi<LayerNode>, selectedElements: DomElement[]) => {
    if (!node.parent) {
        return null;
    }
    if (selectedElements.some((el) => el.domId === node.parent?.data.domId)) {
        return node.parent;
    }
    return parentSelected(node.parent, selectedElements);
};

const allAncestorsLastAndOpen = (
    node: NodeApi<LayerNode>,
    selectedParentNode: NodeApi<LayerNode>,
) => {
    if (node.parent && node.parent !== selectedParentNode) {
        if (node.parent.nextSibling || node.parent.isClosed) {
            return false;
        }
        return allAncestorsLastAndOpen(node.parent, selectedParentNode);
    }
    return true;
};

const VisibilityButton = memo(
    ({ isVisible, onClick }: { isVisible: boolean; onClick: () => void }) => (
        <button
            onClick={onClick}
            style={{ position: 'absolute', right: '4px' }}
            className="w-4 h-4"
        >
            {isVisible ? <Icons.EyeOpen /> : <Icons.EyeClosed />}
        </button>
    ),
);

export const TreeNode = memo(
    observer(
        ({
            node,
            style,
            dragHandle,
        }: {
            node: NodeApi<LayerNode>;
            style: React.CSSProperties;
            treeHovered: boolean;
            dragHandle?: React.RefObject<HTMLDivElement> | any;
        }) => {
            const editorEngine = useEditorEngine();
            const isWindow = node.data.tagName.toLowerCase() === 'body';
            const nodeRef = useRef<HTMLDivElement>(null);
            const isText = ['h1', 'h2', 'h3', 'h4', 'h5', 'h6'].includes(
                node.data.tagName.toLowerCase(),
            );
            const isWindowSelected =
                isWindow &&
                editorEngine.elements.selected.length === 0 &&
                editorEngine.frames.selected.some((el) => el.frame.id === node.data.frameId);

            const { hovered, selected, isParentSelected } = useMemo(
                () => ({
                    hovered: node.data.domId === editorEngine.elements.hovered?.domId,
                    selected: editorEngine.elements.selected.some(
                        (el) => el.domId === node.data.domId,
                    ),
                    isParentSelected: parentSelected(node, editorEngine.elements.selected),
                }),
                [
                    node.data.domId,
                    editorEngine.elements.hovered?.domId,
                    editorEngine.elements.selected,
                ],
            );

            const sendMouseEvent = useCallback(
                async (
                    e: React.MouseEvent<HTMLDivElement>,
                    node: LayerNode,
                    action: MouseAction,
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/layers-tab/tree/tree-node.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
