# Documentation: image-compression.ts

## File Metadata
- **Path**: `apps/web/client/src/utils/upload/image-compression.ts`
- **Type**: TypeScript
- **Size**: 6347 bytes
- **Lines**: 202

## Source Preview

```ts
// Image compression utilities for feedback attachments

export interface CompressionOptions {
    maxWidth?: number;
    maxHeight?: number;
    quality?: number; // 0.1 to 1.0
    format?: 'image/jpeg' | 'image/webp';
    maxSizeBytes?: number;
}

export interface CompressionResult {
    file: File;
    originalSize: number;
    compressedSize: number;
    compressionRatio: number;
}

const DEFAULT_OPTIONS: Required<CompressionOptions> = {
    maxWidth: 1920,
    maxHeight: 1080,
    quality: 0.8,
    format: 'image/jpeg',
    maxSizeBytes: 2 * 1024 * 1024, // 2MB
};

export function canCompressFile(file: File): boolean {
    const compressibleTypes = [
        'image/jpeg',
        'image/jpg',
        'image/png',
        'image/webp',
        'image/bmp',
        'image/tiff',
    ];
    return compressibleTypes.includes(file.type.toLowerCase());
}

export async function compressImage(
    file: File,
    options: CompressionOptions = {},
    onProgress?: (progress: number) => void
): Promise<CompressionResult> {
    const opts = { ...DEFAULT_OPTIONS, ...options };

    if (!canCompressFile(file)) {
        throw new Error(`Cannot compress file type: ${file.type}`);
    }

    onProgress?.(10);

    return new Promise((resolve, reject) => {
        const canvas = document.createElement('canvas');
        const ctx = canvas.getContext('2d');
        const img = new Image();

        img.onload = () => {
            try {
                onProgress?.(30);

                // Calculate new dimensions
                let { width, height } = img;
                const aspectRatio = width / height;

                if (width > opts.maxWidth) {
                    width = opts.maxWidth;
                    height = width / aspectRatio;
                }
                if (height > opts.maxHeight) {
                    height = opts.maxHeight;
                    width = height * aspectRatio;
                }

                canvas.width = width;
                canvas.height = height;

                onProgress?.(50);

                // Draw and compress
                if (ctx) {
                    ctx.drawImage(img, 0, 0, width, height);

                    onProgress?.(70);

                    // Try different quality levels if size is too large
                    let quality = opts.quality;
                    let attempts = 0;
                    const maxAttempts = 5;

                    const tryCompression = () => {
                        canvas.toBlob(
                            (blob) => {
                                if (!blob) {
                                    reject(new Error('Failed to compress image'));
                                    return;
                                }

                                onProgress?.(90);

                                // If still too large and we have attempts left, reduce quality
                                if (blob.size > opts.maxSizeBytes && attempts < maxAttempts) {
```

## Overview

File located at `apps/web/client/src/utils/upload/image-compression.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
