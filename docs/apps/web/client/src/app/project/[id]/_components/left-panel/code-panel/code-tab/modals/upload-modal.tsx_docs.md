# Documentation: upload-modal.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/modals/upload-modal.tsx`
- **Type**: TypeScript
- **Size**: 9827 bytes
- **Lines**: 244

## Source Preview

```tsx
import { Button } from '@onlook/ui/button';
import {
    Dialog,
    DialogContent,
    DialogDescription,
    DialogFooter,
    DialogHeader,
    DialogTitle,
} from '@onlook/ui/dialog';
import { Input } from '@onlook/ui/input';
import { Label } from '@onlook/ui/label';
import { toast } from '@onlook/ui/sonner';
import { cn } from '@onlook/ui/utils';
import { isBinaryFile } from '@onlook/utility';
import path from 'path';
import { useCallback, useEffect, useState } from 'react';

interface UploadModalProps {
    basePath: string;
    show: boolean;
    setShow: (show: boolean) => void;
    onSuccess?: () => void;
    onCreateFile: (filePath: string, content?: string | Uint8Array) => Promise<void>;
}

export const UploadModal = ({
    basePath,
    show,
    setShow,
    onSuccess,
    onCreateFile,
}: UploadModalProps) => {

    const [currentPath, setCurrentPath] = useState(basePath);
    const [selectedFiles, setSelectedFiles] = useState<FileList | null>(null);
    const [isLoading, setIsLoading] = useState(false);
    const [isDragging, setIsDragging] = useState(false);

    // Update currentPath when basePath prop changes
    useEffect(() => {
        setCurrentPath(basePath);
    }, [basePath]);

    const handleFileSelect = (event: React.ChangeEvent<HTMLInputElement>) => {
        setSelectedFiles(event.target.files);
    };

    const handleDrop = useCallback((event: React.DragEvent) => {
        event.preventDefault();
        setIsDragging(false);
        const files = event.dataTransfer.files;
        if (files.length > 0) {
            setSelectedFiles(files);
        }
    }, []);

    const handleDragOver = useCallback((event: React.DragEvent) => {
        event.preventDefault();
        setIsDragging(true);
    }, []);

    const handleDragLeave = useCallback((event: React.DragEvent) => {
        event.preventDefault();
        setIsDragging(false);
    }, []);

    const handleSubmit = async () => {
        if (!selectedFiles || selectedFiles.length === 0) return;

        try {
            setIsLoading(true);

            for (let i = 0; i < selectedFiles.length; i++) {
                const file = selectedFiles[i];
                if (!file) continue;

                const fileName = file.name;
                const fullPath = path.join(currentPath, fileName).replace(/\\/g, '/');
                const isBinary = isBinaryFile(fileName);

                const content = await new Promise<string | Uint8Array>((resolve, reject) => {
                    const reader = new FileReader();
                    reader.onload = () => {
                        if (isBinary) {
                            // For binary files, convert ArrayBuffer to Uint8Array
                            resolve(new Uint8Array(reader.result as ArrayBuffer));
                        } else {
                            // For text files, use string result
                            resolve(reader.result as string);
                        }
                    };
                    reader.onerror = () => reject(reader.error);

                    // Use appropriate read method
                    if (isBinary) {
                        reader.readAsArrayBuffer(file);
                    } else {
                        reader.readAsText(file);
                    }
                });
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/modals/upload-modal.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
