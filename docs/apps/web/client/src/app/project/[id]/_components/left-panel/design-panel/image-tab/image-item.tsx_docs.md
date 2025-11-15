# Documentation: image-item.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/image-tab/image-item.tsx`
- **Type**: TypeScript
- **Size**: 12397 bytes
- **Lines**: 306

## Source Preview

```tsx
'use client';

import { useFile } from '@onlook/file-system/hooks';
import type { ImageContentData } from '@onlook/models';
import {
    AlertDialog,
    AlertDialogAction,
    AlertDialogCancel,
    AlertDialogContent,
    AlertDialogDescription,
    AlertDialogFooter,
    AlertDialogHeader,
    AlertDialogTitle
} from '@onlook/ui/alert-dialog';
import { Button } from '@onlook/ui/button';
import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuItem,
    DropdownMenuTrigger
} from '@onlook/ui/dropdown-menu';
import { Icons } from '@onlook/ui/icons';
import { Input } from '@onlook/ui/input';
import { getMimeType, isVideoFile } from '@onlook/utility';
import { useEffect, useState } from 'react';
import { toast } from 'sonner';

interface ImageItemProps {
    image: {
        name: string;
        path: string;
        mimeType?: string;
    };
    projectId: string;
    branchId: string;
    onImageDragStart: (e: React.DragEvent<HTMLDivElement>, image: ImageContentData) => void;
    onImageDragEnd: () => void;
    onImageMouseDown: () => void;
    onImageMouseUp: () => void;
    onRename: (oldPath: string, newName: string) => Promise<void>;
    onDelete: (filePath: string) => Promise<void>;
    onAddToChat: (imagePath: string) => void;
}

export const ImageItem = ({ image, projectId, branchId, onImageDragStart, onImageDragEnd, onImageMouseDown, onImageMouseUp, onRename, onDelete, onAddToChat }: ImageItemProps) => {
    const { content, loading } = useFile(projectId, branchId, image.path);
    const [imageUrl, setImageUrl] = useState<string | null>(null);
    const [isDisabled, setIsDisabled] = useState(false);
    const [isRenaming, setIsRenaming] = useState(false);
    const [newName, setNewName] = useState(image.name);
    const [showDeleteDialog, setShowDeleteDialog] = useState(false);
    const [dropdownOpen, setDropdownOpen] = useState(false);

    // Check if the file is a video
    const isVideo = isVideoFile(image.name);

    // Convert content to data URL for display
    useEffect(() => {
        if (!content) {
            setImageUrl(null);
            return;
        }

        // Handle SVG files (text content)
        if (typeof content === 'string' && image.name.toLowerCase().endsWith('.svg')) {
            // Create data URL for SVG
            const svgDataUrl = `data:image/svg+xml;base64,${btoa(content)}`;
            setImageUrl(svgDataUrl);
            return;
        }

        // Handle other text files (shouldn't happen for images, but just in case)
        if (typeof content === 'string') {
            setImageUrl(null);
            return;
        }

        // Handle binary content (PNG, JPG, videos, etc.)
        const blob = new Blob([content as BlobPart], { type: image.mimeType || 'image/*' });
        const url = URL.createObjectURL(blob);
        setImageUrl(url);

        // Clean up function to revoke object URL (only for blob URLs)
        return () => {
            URL.revokeObjectURL(url);
        };
    }, [content, image.mimeType, image.name]);

    // Close dropdown when entering rename mode or showing delete dialog
    useEffect(() => {
        if (isRenaming || showDeleteDialog) {
            setDropdownOpen(false);
        }
    }, [isRenaming, showDeleteDialog]);

    if (loading) {
        return (
            <div className="aspect-square bg-background-secondary rounded-md border border-border-primary flex items-center justify-center">
                <Icons.Reload className="w-4 h-4 animate-spin text-foreground-secondary" />
            </div>
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/image-tab/image-item.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
