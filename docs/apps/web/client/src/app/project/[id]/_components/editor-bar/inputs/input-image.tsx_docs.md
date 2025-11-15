# Documentation: input-image.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/editor-bar/inputs/input-image.tsx`
- **Type**: TypeScript
- **Size**: 13715 bytes
- **Lines**: 302

## Source Preview

```tsx
'use client';

import { useEditorEngine } from '@/components/store/editor';
import { DefaultSettings } from '@onlook/constants';
import { LeftPanelTabValue, type ImageContentData } from '@onlook/models';
import { Button } from '@onlook/ui/button';
import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuItem,
    DropdownMenuTrigger,
} from '@onlook/ui/dropdown-menu';
import { Icons } from '@onlook/ui/icons';
import { Separator } from '@onlook/ui/separator';
import { addImageFolderPrefix } from '@onlook/utility';
import { observer } from 'mobx-react-lite';
import { useCallback, useEffect, useRef, useState } from 'react';
import type { ImageFit } from '../hooks/use-background-image-update';
import { useBackgroundImage } from '../hooks/use-background-image-update';
import { useDropdownControl } from '../hooks/use-dropdown-manager';
import { HoverOnlyTooltip } from '../hover-tooltip';
import { ToolbarButton } from '../toolbar-button';

export const InputImage = observer(() => {
    const editorEngine = useEditorEngine();
    const fileInputRef = useRef<HTMLInputElement>(null);
    const [isUploading, setIsUploading] = useState(false);
    const [uploadError, setUploadError] = useState<string | null>(null);

    const previewImage = editorEngine.image.previewImage ?? editorEngine.image.selectedImage;

    const {
        IMAGE_FIT_OPTIONS,
        fillOption,
        currentBackgroundImage,
        handleFillOptionChange,
        removeBackground,
    } = useBackgroundImage(editorEngine);

    const currentFillOptionLabel =
        IMAGE_FIT_OPTIONS.find((opt) => opt.value === fillOption)?.label ?? 'Fill';

    const { isOpen, onOpenChange } = useDropdownControl({
        id: 'input-image-dropdown',
    });

    const handleSelectFromLibrary = useCallback(() => {
        editorEngine.state.leftPanelTab = LeftPanelTabValue.IMAGES;
        editorEngine.state.leftPanelLocked = true;
    }, []);

    const handleUploadFromComputer = useCallback(() => {
        fileInputRef.current?.click();
    }, []);

    const handleFileChange = useCallback(async (e: React.ChangeEvent<HTMLInputElement>) => {
        const file = e.target.files?.[0];
        if (!file?.type.startsWith('image/')) {
            setUploadError('Please select a valid image file');
            return;
        }

        setIsUploading(true);
        setUploadError(null);

        try {
            await editorEngine.image.upload(file, DefaultSettings.IMAGE_FOLDER);

            const reader = new FileReader();
            reader.onload = (event) => {
                const result = event.target?.result as string;
                const imageData: ImageContentData = {
                    originPath: `${DefaultSettings.IMAGE_FOLDER}/${file.name}`,
                    content: result,
                    fileName: file.name,
                    mimeType: file.type,
                };

                editorEngine.image.setSelectedImage(imageData);
                editorEngine.image.setPreviewImage(imageData);
                setIsUploading(false);
            };
            reader.readAsDataURL(file);
        } catch (error) {
            console.error('Failed to upload image:', error);
            setUploadError(error instanceof Error ? error.message : 'Failed to upload image');
            setIsUploading(false);
        }

        e.target.value = '';
    }, []);

    const handleFillOptionChangeInternal = (option: ImageFit) => {
        handleFillOptionChange(option);
    };

    const handleClose = () => {
        editorEngine.image.setIsSelectingImage(false);
        editorEngine.image.setPreviewImage(null);
        editorEngine.image.setSelectedImage(null);
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/editor-bar/inputs/input-image.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
