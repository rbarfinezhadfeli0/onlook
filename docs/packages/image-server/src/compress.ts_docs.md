# Documentation: compress.ts

## File Metadata
- **Path**: `packages/image-server/src/compress.ts`
- **Type**: TypeScript
- **Size**: 7810 bytes
- **Lines**: 252

## Source Preview

```ts
import fs from 'node:fs/promises';
import path from 'path';
import sharp, { type Sharp } from 'sharp';
import type { CompressionOptions, CompressionResult, SupportedFormat } from './types';

export async function compressImageServer(
    input: string | Buffer,
    outputPath?: string,
    options: CompressionOptions = {},
): Promise<CompressionResult> {
    try {
        const {
            quality = 80,
            width,
            height,
            format = 'auto',
            progressive = true,
            mozjpeg = true,
            effort = 4,
            compressionLevel = 6,
            keepAspectRatio = true,
            withoutEnlargement = true,
        } = options;

        // Check if input is a file path and determine if we should skip certain formats
        if (typeof input === 'string') {
            const fileExtension = path.extname(input).toLowerCase();
            if (fileExtension === '.ico' || fileExtension === '.svg') {
                return {
                    success: false,
                    error: `Skipping ${fileExtension.toUpperCase()} file - format not supported for compression. Use original file instead.`,
                };
            }
        }

        // Initialize Sharp instance
        let sharpInstance = sharp(input);
        let originalSize: number | undefined;

        if (typeof input === 'string') {
            // Input is a file path
            const stats = await fs.stat(input);
            originalSize = stats.size;
        } else {
            // Input is a buffer
            originalSize = input.length;
        }

        // Get metadata to determine output format if auto
        const metadata = await sharpInstance.metadata();
        let outputFormat: SupportedFormat = format as SupportedFormat;

        // Additional check for SVG from metadata (in case they come as buffers)
        if (metadata.format === 'svg') {
            return {
                success: false,
                error: `Skipping SVG format - not supported for compression. Use original file instead.`,
            };
        }

        if (format === 'auto') {
            outputFormat = determineOptimalFormat(metadata.format);
        }

        // Apply resizing if dimensions are provided
        if (width || height) {
            const resizeOptions = {
                width,
                height,
                fit: keepAspectRatio ? sharp.fit.inside : sharp.fit.fill,
                withoutEnlargement,
            };
            sharpInstance = sharpInstance.resize(resizeOptions);
        }

        // Apply format-specific compression
        sharpInstance = applyFormatCompression(sharpInstance, outputFormat, {
            quality,
            progressive,
            mozjpeg,
            effort,
            compressionLevel,
        });

        let result: CompressionResult;

        if (outputPath) {
            // Save to file
            const info = await sharpInstance.toFile(outputPath);
            const compressedSize = info.size;

            result = {
                success: true,
                originalSize,
                compressedSize,
                compressionRatio: originalSize
                    ? ((originalSize - compressedSize) / originalSize) * 100
                    : undefined,
                outputPath,
            };
```

## Overview

File located at `packages/image-server/src/compress.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
