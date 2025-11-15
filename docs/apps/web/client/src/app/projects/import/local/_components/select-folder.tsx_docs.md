# Documentation: select-folder.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/import/local/_components/select-folder.tsx`
- **Type**: TypeScript
- **Size**: 19089 bytes
- **Lines**: 499

## Source Preview

```tsx
import {
    ProcessedFileType,
    type NextJsProjectValidation,
    type ProcessedFile,
} from '@/app/projects/types';
import { IGNORED_UPLOAD_DIRECTORIES, IGNORED_UPLOAD_FILES } from '@onlook/constants';
import { Button } from '@onlook/ui/button';
import { CardDescription, CardTitle } from '@onlook/ui/card';
import { Icons } from '@onlook/ui/icons';
import { isBinaryFile } from '@onlook/utility';
import { motion } from 'motion/react';
import { useCallback, useRef, useState } from 'react';
import { StepContent, StepFooter, StepHeader } from '../../steps';
import { useProjectCreation } from '../_context';

declare module 'react' {
    interface InputHTMLAttributes<T> extends HTMLAttributes<T> {
        webkitdirectory?: string;
        directory?: string;
    }
}

export const NewSelectFolder = () => {
    const {
        projectData,
        setProjectData,
        prevStep,
        nextStep,
        resetProjectData,
        validateNextJsProject,
    } = useProjectCreation();
    const [isDragging, setIsDragging] = useState(false);
    const [isUploading, setIsUploading] = useState(false);
    const [error, setError] = useState('');
    const [validation, setValidation] = useState<NextJsProjectValidation | null>(null);
    const fileInputRef = useRef<HTMLInputElement>(null);

    const extractProjectName = (files: ProcessedFile[]): string | null => {
        const packageJsonFile = files.find(
            (f) => f.path.endsWith('package.json') && f.type === ProcessedFileType.TEXT,
        );

        if (packageJsonFile) {
            try {
                const packageJson = JSON.parse(packageJsonFile.content as string);
                return packageJson.name || null;
            } catch (error) {
                console.warn('Error parsing package.json for name:', error);
            }
        }

        return null;
    };

    const handleClickUpload = () => {
        fileInputRef.current?.click();
    };

    const filterAndProcessFiles = async (files: File[]): Promise<ProcessedFile[]> => {
        const processedFiles: ProcessedFile[] = [];
        const MAX_FILE_SIZE = 10 * 1024 * 1024; // 10MB

        // Find the common root path from all files
        const allPaths = files.map((file) => (file).webkitRelativePath || file.name);

        if (!allPaths[0]) {
            return processedFiles;
        }

        const rootPath =
            allPaths.length > 0 && allPaths[0].includes('/') ? allPaths[0].split('/')[0] : '';

        for (const file of files) {
            // Get relative path from webkitRelativePath or name
            // Remove the root path from the relative path
            let relativePath = (file).webkitRelativePath || file.name;
            if (!rootPath) {
                continue;
            }
            relativePath = relativePath.replace(rootPath, '').replace(/^\//, '');

            // Skip ignored directories
            if (
                IGNORED_UPLOAD_DIRECTORIES.some(
                    (dir) => relativePath.includes(`${dir}/`) || relativePath.startsWith(`${dir}/`),
                )
            ) {
                continue;
            }

            // Skip ignored files
            if (IGNORED_UPLOAD_FILES.includes(file.name)) {
                continue;
            }

            let processedFile: ProcessedFile;

            // Skip if file is too large
            if (file.size > MAX_FILE_SIZE) {
                console.warn(`Skipping large file: ${file.name} (${file.size} bytes)`);
```

## Overview

File located at `apps/web/client/src/app/projects/import/local/_components/select-folder.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
