# Documentation: page-tree-node.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/layers-tab/tree/page-tree-node.tsx`
- **Type**: TypeScript
- **Size**: 6389 bytes
- **Lines**: 184

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import type { PageNode } from '@onlook/models/pages';
import {
    ContextMenu,
    ContextMenuContent,
    ContextMenuItem,
    ContextMenuTrigger,
} from '@onlook/ui/context-menu';
import { Icons } from '@onlook/ui/icons';
import { toast } from '@onlook/ui/sonner';
import { cn } from '@onlook/ui/utils';
import { observer } from 'mobx-react-lite';
import { motion } from 'motion/react';
import { useState } from 'react';
import { PageModal } from '../../page-tab/page-modal';

interface PageTreeNodeProps {
    node: {
        data: PageNode;
        toggle: () => void;
        select: () => void;
        isOpen: boolean;
    };
    style: React.CSSProperties;
}

export const PageTreeNode: React.FC<PageTreeNodeProps> = observer(({ node, style }) => {
    const editorEngine = useEditorEngine();
    const [showModal, setShowModal] = useState(false);
    const [modalMode, setModalMode] = useState<'create' | 'rename'>('create');

    const hasChildren = node.data.children && node.data.children.length > 0;
    const isActive = editorEngine.pages.isNodeActive(node.data);

    const getBaseName = (fullPath: string) => {
        return fullPath.split('/').pop() ?? '';
    };

    const handleClick = async (e: React.MouseEvent) => {
        if (hasChildren) {
            node.toggle();
        }

        const webviewId = editorEngine.frames.selected[0]?.frame.id;
        if (webviewId) {
            editorEngine.pages.setActivePath(webviewId, node.data.path);
        }

        editorEngine.pages.setCurrentPath(node.data.path);
        node.select();

        await editorEngine.pages.navigateTo(node.data.path);
    };

    const handleRename = () => {
        setModalMode('rename');
        setShowModal(true);
    };

    const handleCreate = () => {
        setModalMode('create');
        setShowModal(true);
    };

    const handleDelete = async () => {
        try {
            await editorEngine.pages.deletePage(
                node.data.path,
                node.data.children && node.data.children?.length > 0 ? true : false,
            );
        } catch (error) {
            console.error('Failed to delete page:', error);
            toast.error('Failed to delete page', {
                description: error instanceof Error ? error.message : String(error),
            });
        }
    };

    const handleDuplicate = async () => {
        try {
            await editorEngine.pages.duplicatePage(node.data.path, node.data.path);

            toast('Page duplicated!');
        } catch (error) {
            console.error('Failed to duplicate page:', error);
            toast.error('Failed to duplicate page', {
                description: error instanceof Error ? error.message : String(error),
            });
        }
    };

    const menuItems = [
        {
            label: 'Create New Page',
            action: handleCreate,
            icon: <Icons.File className="mr-2 h-4 w-4" />,
        },
        {
            label: 'Duplicate Page',
            action: handleDuplicate,
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/layers-tab/tree/page-tree-node.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
