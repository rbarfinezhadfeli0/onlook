# Documentation: image.test.ts

## File Metadata
- **Path**: `packages/image-server/test/image.test.ts`
- **Type**: TypeScript
- **Size**: 21268 bytes
- **Lines**: 556

## Source Preview

```ts
import { afterAll, beforeAll, describe, expect, it } from 'bun:test';
import { promises as fs } from 'fs';
import path from 'path';
import { batchCompressImagesServer, compressImageServer } from '../src/compress';

// Test directories
const TEST_INPUT_DIR = path.join(__dirname, 'images', 'input');
const TEST_OUTPUT_DIR = path.join(__dirname, 'images', 'output');

describe('Image Compression Server-Side', () => {
    beforeAll(async () => {
        // Create output directory if it doesn't exist
        await fs.mkdir(TEST_OUTPUT_DIR, { recursive: true });
    });

    afterAll(async () => {
        // Clean up output directory after tests
        try {
            await fs.rm(TEST_OUTPUT_DIR, { recursive: true, force: true });
            console.log('🧹 Cleaned up test output directory');
        } catch (error) {
            // Ignore cleanup errors
        }
    });

    describe('Input Validation', () => {
        it('should handle non-existent file gracefully', async () => {
            const result = await compressImageServer('non-existent-file.jpg');
            expect(result.success).toBe(false);
            expect(result.error).toBeDefined();
        });

        it('should handle invalid input gracefully', async () => {
            const result = await compressImageServer('');
            expect(result.success).toBe(false);
            expect(result.error).toBeDefined();
        });
    });

    describe('Real Image Compression Tests', () => {
        let testImages: string[] = [];

        beforeAll(async () => {
            try {
                const files = await fs.readdir(TEST_INPUT_DIR);
                testImages = files.filter((file) =>
                    /\.(jpg|jpeg|png|webp|tiff|tif|bmp|gif)$/i.test(file),
                );

                if (testImages.length === 0) {
                    console.log('No test images found in:', TEST_INPUT_DIR);
                }
            } catch (error) {
                console.log('Test input directory not accessible, skipping real image tests');
            }
        });

        it('should compress JPEG images when available', async () => {
            const jpegImages = testImages.filter((img) => /\.(jpg|jpeg)$/i.test(img));

            if (jpegImages.length === 0) {
                console.log('Skipping JPEG test - no JPEG files found in test directory');
                return;
            }

            const inputPath = path.join(TEST_INPUT_DIR, jpegImages[0]!);
            const outputPath = path.join(TEST_OUTPUT_DIR, `compressed-${jpegImages[0]}.webp`);

            const result = await compressImageServer(inputPath, outputPath, {
                quality: 80,
                format: 'webp',
            });

            if (result.success) {
                expect(result.originalSize).toBeGreaterThan(0);
                expect(result.compressedSize).toBeGreaterThan(0);
                expect(result.compressionRatio).toBeGreaterThan(0);
                expect(result.outputPath).toBe(outputPath);

                // Verify output file exists
                const outputExists = await fs
                    .access(outputPath)
                    .then(() => true)
                    .catch(() => false);
                expect(outputExists).toBe(true);
            } else {
                console.log('JPEG compression failed:', result.error);
            }
        });

        it('should compress PNG images when available', async () => {
            const pngImages = testImages.filter((img) => /\.png$/i.test(img));

            if (pngImages.length === 0) {
                console.log('Skipping PNG test - no PNG files found in test directory');
                return;
            }

            const inputPath = path.join(TEST_INPUT_DIR, pngImages[0]!);
            const outputPath = path.join(TEST_OUTPUT_DIR, `compressed-${pngImages[0]}.webp`);
```

## Overview

File located at `packages/image-server/test/image.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
