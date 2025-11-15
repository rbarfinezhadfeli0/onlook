# Documentation: upload-modal.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/brand-tab/font-panel/upload-modal.tsx`
- **Type**: TypeScript
- **Size**: 12118 bytes
- **Lines**: 258

## Source Preview

```tsx
import {
    AlertDialog,
    AlertDialogContent,
    AlertDialogFooter,
    AlertDialogTitle,
} from '@onlook/ui/alert-dialog';
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';
import { observer } from 'mobx-react-lite';
import { useState, useRef } from 'react';
import type { FontFile } from './font-files';
import FontFiles from './font-files';
import { extractFontParts } from '@onlook/utility';

interface UploadModalProps {
    isOpen: boolean;
    onOpenChange: (open: boolean) => void;
    onUpload: (fonts: FontFile[]) => Promise<boolean>;
    isUploading?: boolean;
}

const UploadModal = observer(
    ({ isOpen, onOpenChange, onUpload, isUploading = false }: UploadModalProps) => {
        const [fontFiles, setFontFiles] = useState<FontFile[]>([]);
        const fileInputRef = useRef<HTMLInputElement>(null);

        const handleFileChange = async (event: React.ChangeEvent<HTMLInputElement>) => {
            if (event.target.files) {
                const newFiles = await Promise.all(
                    Array.from(event.target.files).map(async (file) => {
                        const buffer = await file.arrayBuffer();
                        const parts = extractFontParts(file.name);
                        return {
                            name: parts.family,
                            file: {
                                name: file.name,
                                buffer: Array.from(new Uint8Array(buffer)),
                            },
                            weight: parts.weight,
                            style: parts.style,
                        };
                    }),
                );
                setFontFiles([...fontFiles, ...newFiles]);
                if (fileInputRef.current) {
                    fileInputRef.current.value = '';
                }
            }
        };

        const handleDrop = async (event: React.DragEvent<HTMLDivElement>) => {
            event.preventDefault();
            if (event.dataTransfer.files) {
                const newFiles = await Promise.all(
                    Array.from(event.dataTransfer.files).map(async (file) => {
                        const buffer = await file.arrayBuffer();
                        const parts = extractFontParts(file.name);
                        return {
                            name: parts.family,
                            file: {
                                name: file.name,
                                buffer: Array.from(new Uint8Array(buffer)),
                            },
                            weight: parts.weight,
                            style: parts.style,
                        };
                    }),
                );
                setFontFiles([...fontFiles, ...newFiles]);
                if (fileInputRef.current) {
                    fileInputRef.current.value = '';
                }
            }
        };

        const handleDragOver = (event: React.DragEvent<HTMLDivElement>) => {
            event.preventDefault();
        };

        const handleWeightChange = (index: number, weight: string) => {
            const updatedFiles = [...fontFiles];
            if (updatedFiles[index]) {
                updatedFiles[index].weight = weight;
                setFontFiles(updatedFiles);
            }
        };

        const handleStyleChange = (index: number, style: string) => {
            const updatedFiles = [...fontFiles];
            if (updatedFiles[index]) {
                updatedFiles[index].style = style;
                setFontFiles(updatedFiles);
            }
        };

        const handleRemoveFont = (index: number) => {
            const updatedFiles = [...fontFiles];
            if (updatedFiles[index]) {
                updatedFiles.splice(index, 1);
                setFontFiles(updatedFiles);
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/brand-tab/font-panel/upload-modal.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
