# Documentation: image.tsx

## File Metadata
- **Path**: `apps/web/client/src/components/ui/settings-modal/site/image.tsx`
- **Type**: TypeScript
- **Size**: 4957 bytes
- **Lines**: 161

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { DefaultSettings } from '@onlook/constants';
import { Button } from '@onlook/ui/button';
import { urlToRelativePath } from '@onlook/utility/src/image';
import React, {
    forwardRef,
    useCallback,
    useEffect,
    useImperativeHandle,
    useRef,
    useState,
} from 'react';

export interface ImagePickerRef {
    reset: () => void;
}

const ImagePicker = forwardRef<
    ImagePickerRef,
    { onImageSelect: (file: File) => void; url?: string }
>(({ onImageSelect, url }, ref) => {
    const [selectedImage, setSelectedImage] = useState<string | null>(url ?? null);
    const [isDragging, setIsDragging] = useState(false);
    const fileInputRef = useRef<HTMLInputElement>(null);

    const editorEngine = useEditorEngine();

    const loadImage = async (url: string) => {
        const relativeUrl = urlToRelativePath(url);
        const fullPath = `${DefaultSettings.IMAGE_FOLDER}${relativeUrl}`;
        const image = editorEngine.image.search(fullPath);

        if (image) {
            const imageContent = await editorEngine.image.readImageContent(image);
            if (imageContent) {
                setSelectedImage(imageContent.content);
            }
        }
    };

    useEffect(() => {
        if (url) {
            loadImage(url);
        } else {
            setSelectedImage(null);
        }
    }, [url]);

    const handleDragOver = useCallback((e: React.DragEvent) => {
        e.preventDefault();
        setIsDragging(true);
    }, []);

    const handleDragLeave = useCallback((e: React.DragEvent) => {
        e.preventDefault();
        setIsDragging(false);
    }, []);

    const handleDrop = useCallback(async (e: React.DragEvent) => {
        e.preventDefault();
        setIsDragging(false);

        const files = Array.from(e.dataTransfer.files);
        const imageFile = files.find((file) => file.type.startsWith('image/'));
        if (imageFile) {
            await saveImage(imageFile);
        }
    }, []);

    const handleFileSelect = useCallback(async (e: React.ChangeEvent<HTMLInputElement>) => {
        const files = Array.from(e.target.files ?? []);
        const imageFile = files.find((file) => file.type.startsWith('image/'));
        if (imageFile) {
            await saveImage(imageFile);
        }
    }, []);

    const handleButtonClick = useCallback((e: React.MouseEvent) => {
        e.preventDefault();
        fileInputRef.current?.click();
    }, []);

    const reset = useCallback(async () => {
        if (url) {
            const image = editorEngine.image.search(url);
            if (image) {
                const imageContent = await editorEngine.image.readImageContent(image);
                if (imageContent) {
                    setSelectedImage(imageContent.content);
                }
            } else {
                setSelectedImage(url);
            }
        } else {
            setSelectedImage(null);
        }

        if (fileInputRef.current) {
            fileInputRef.current.value = '';
        }
```

## Overview

File located at `apps/web/client/src/components/ui/settings-modal/site/image.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
