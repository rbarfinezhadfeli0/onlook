# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/page-tab/index.tsx`
- **Type**: TypeScript
- **Size**: 8297 bytes
- **Lines**: 211

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import type { PageNode } from '@onlook/models/pages';
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';
import { Input } from '@onlook/ui/input';
import { Tooltip, TooltipContent, TooltipPortal, TooltipTrigger } from '@onlook/ui/tooltip';
import { observer } from 'mobx-react-lite';
import { useEffect, useMemo, useRef, useState } from 'react';
import { type NodeApi, type RowRendererProps, Tree, type TreeApi } from 'react-arborist';
import useResizeObserver from 'use-resize-observer';
import { PageTreeNode } from '../layers-tab/tree/page-tree-node';
import { PageTreeRow } from '../layers-tab/tree/page-tree-row';
import { PageModal } from './page-modal';

export const PagesTab = observer(() => {
    const editorEngine = useEditorEngine();
    const { ref, width, height } = useResizeObserver();
    const [showCreateModal, setShowCreateModal] = useState(false);
    const [searchQuery, setSearchQuery] = useState('');
    const [highlightedIndex, setHighlightedIndex] = useState<number | null>(null);
    const treeRef = useRef<TreeApi<PageNode>>(null);
    const inputRef = useRef<HTMLInputElement>(null);

    // TODO: use file system like code tab
    useEffect(() => {
        editorEngine.pages.scanPages();
    }, []);

    const filteredPages = useMemo(() => {
        if (!searchQuery.trim()) {
            return editorEngine.pages.tree;
        }

        const searchLower = searchQuery.toLowerCase();

        const getDisplayName = (node: PageNode) => {
            return node.name;
        };

        const filterNodes = (nodes: PageNode[]): PageNode[] => {
            return nodes.reduce<PageNode[]>((filtered, node) => {
                const displayName = getDisplayName(node);
                const matches = displayName.toLowerCase().includes(searchLower);
                const childMatches = node.children ? filterNodes(node.children) : [];

                if (matches || childMatches.length > 0) {
                    const newNode = { ...node };
                    if (childMatches.length > 0) {
                        newNode.children = childMatches;
                    }
                    filtered.push(newNode);
                }

                return filtered;
            }, []);
        };

        return filterNodes(editorEngine.pages.tree);
    }, [editorEngine.pages.tree, searchQuery]);

    const handleKeyDown = async (e: React.KeyboardEvent) => {
        if (e.key === 'Escape') {
            setSearchQuery('');
            inputRef.current?.blur();
            setHighlightedIndex(null);
            return;
        }

        const flattenedNodes = treeRef.current?.visibleNodes ?? [];

        if (flattenedNodes.length === 0) {
            return;
        }

        if (e.key === 'ArrowDown' || e.key === 'ArrowUp') {
            e.preventDefault();

            if (highlightedIndex === null) {
                setHighlightedIndex(e.key === 'ArrowDown' ? 0 : flattenedNodes.length - 1);
                return;
            }

            const newIndex =
                e.key === 'ArrowDown'
                    ? Math.min(highlightedIndex + 1, flattenedNodes.length - 1)
                    : Math.max(highlightedIndex - 1, 0);

            setHighlightedIndex(newIndex);

            // Ensure highlighted item is visible
            const node = flattenedNodes[newIndex];
            if (node) {
                treeRef.current?.scrollTo(node.id);
            }
        }

        if (e.key === 'Enter' && highlightedIndex !== null) {
            const selectedNode = flattenedNodes[highlightedIndex];
            if (selectedNode && !selectedNode.isInternal) {
                try {
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/page-tab/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
