# Documentation: page-selector.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/canvas/frame/top-bar/page-selector.tsx`
- **Type**: TypeScript
- **Size**: 8981 bytes
- **Lines**: 216

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { LeftPanelTabValue, type Frame, type PageNode } from '@onlook/models';
import { Button } from '@onlook/ui/button';
import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuItem,
    DropdownMenuTrigger,
} from '@onlook/ui/dropdown-menu';
import { Icons } from '@onlook/ui/icons';
import { Separator } from '@onlook/ui/separator';
import { cn } from '@onlook/ui/utils';
import { inferPageFromUrl, pathsEqual } from '@onlook/utility';
import { observer } from 'mobx-react-lite';
import React, { useMemo, useState } from 'react';
import { HoverOnlyTooltip } from '../../../editor-bar/hover-tooltip';
import { PageModal } from '../../../left-panel/design-panel/page-tab/page-modal';

interface PageSelectorProps {
    frame: Frame;
    className?: string;
    tooltipSide?: "top" | "bottom" | "left" | "right";
    showIcon?: boolean;
    buttonSize?: "sm" | "default" | "lg";
    buttonClassName?: string;
}

export const PageSelector = observer(({ frame, className, tooltipSide = "top", showIcon = false, buttonSize = "sm", buttonClassName }: PageSelectorProps) => {
    const editorEngine = useEditorEngine();
    const [showCreateModal, setShowCreateModal] = useState(false);
    const [isOpen, setIsOpen] = useState(false);

    // Get inferred current page from URL immediately
    const inferredCurrentPage = useMemo(() => inferPageFromUrl(frame.url), [frame.url]);

    // Flatten the page tree to get all pages for finding current page
    const flattenPages = (pages: PageNode[]): PageNode[] => {
        return pages.reduce<PageNode[]>((acc, page) => {
            acc.push(page);
            if (page.children) {
                acc.push(...flattenPages(page.children));
            }
            return acc;
        }, []);
    };

    const allPages = useMemo(() => {
        return flattenPages(editorEngine.pages.tree);
    }, [editorEngine.pages.tree]);

    // Find the current page based on the frame URL
    const currentPage = useMemo(() => {
        const framePathname = new URL(frame.url).pathname;
        return allPages.find(page => {
            const pagePath = page.path === '/' ? '' : page.path;
            return pathsEqual(framePathname, pagePath) || pathsEqual(framePathname, page.path);
        });
    }, [frame.url, allPages]);

    // Render pages recursively with indentation
    const renderPageItems = (pages: PageNode[], depth = 0): React.ReactElement[] => {
        const items: React.ReactElement[] = [];

        for (const page of pages) {
            const isCurrentPage = currentPage?.id === page.id;
            const hasChildren = page.children && page.children.length > 0;

            items.push(
                <DropdownMenuItem
                    key={page.id}
                    onClick={() => handlePageSelect(page)}
                    className={cn(
                        "cursor-pointer",
                        isCurrentPage && "bg-accent"
                    )}
                >
                    <div className="flex items-center w-full" style={{ paddingLeft: `${depth * 16}px` }}>
                        {hasChildren ? (
                            <Icons.Directory className="w-4 h-4 mr-2" />
                        ) : (
                            <Icons.File className="w-4 h-4 mr-2" />
                        )}
                        <span className="truncate">{page.name}</span>
                        {isCurrentPage && (
                            <Icons.Check className="ml-auto h-3 w-3" />
                        )}
                    </div>
                </DropdownMenuItem>
            );

            // Render children recursively
            if (page.children && page.children.length > 0) {
                items.push(...renderPageItems(page.children, depth + 1));
            }
        }

        return items;
    };

    const displayPages = useMemo(() => {
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/canvas/frame/top-bar/page-selector.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
