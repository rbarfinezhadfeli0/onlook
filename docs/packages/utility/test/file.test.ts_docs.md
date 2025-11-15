# Documentation: file.test.ts

## File Metadata
- **Path**: `packages/utility/test/file.test.ts`
- **Type**: TypeScript
- **Size**: 9637 bytes
- **Lines**: 244

## Source Preview

```ts
import { describe, expect, it } from 'bun:test';
import { getMimeType, isImageFile, isVideoFile } from '../src/file';

describe('getMimeType', () => {
    it('returns correct MIME type for .ico', () => {
        expect(getMimeType('favicon.ico')).toBe('image/x-icon');
    });
    it('returns correct MIME type for .png', () => {
        expect(getMimeType('image.png')).toBe('image/png');
    });
    it('returns correct MIME type for .jpg', () => {
        expect(getMimeType('photo.jpg')).toBe('image/jpeg');
    });
    it('returns correct MIME type for .jpeg', () => {
        expect(getMimeType('photo.JPEG')).toBe('image/jpeg');
    });
    it('returns correct MIME type for .svg', () => {
        expect(getMimeType('vector.SVG')).toBe('image/svg+xml');
    });
    it('returns correct MIME type for .gif', () => {
        expect(getMimeType('animation.gif')).toBe('image/gif');
    });
    it('returns correct MIME type for .webp', () => {
        expect(getMimeType('image.webp')).toBe('image/webp');
    });
    it('returns correct MIME type for .bmp', () => {
        expect(getMimeType('bitmap.bmp')).toBe('image/bmp');
    });
    it('returns application/octet-stream for unknown extension', () => {
        expect(getMimeType('file.unknown')).toBe('application/octet-stream');
    });
    it('handles uppercase extensions', () => {
        expect(getMimeType('UPPERCASE.JPG')).toBe('image/jpeg');
    });
    it('handles filenames without extension', () => {
        expect(getMimeType('noextension')).toBe('application/octet-stream');
    });
});

describe('isImageFile', () => {
    describe('should return true for supported image formats', () => {
        it('returns true for JPEG files', () => {
            expect(isImageFile('photo.jpg')).toBe(true);
            expect(isImageFile('image.jpeg')).toBe(true);
        });

        it('returns true for PNG files', () => {
            expect(isImageFile('image.png')).toBe(true);
        });

        it('returns true for GIF files', () => {
            expect(isImageFile('animation.gif')).toBe(true);
        });

        it('returns true for WebP files', () => {
            expect(isImageFile('image.webp')).toBe(true);
        });

        it('returns true for SVG files', () => {
            expect(isImageFile('vector.svg')).toBe(true);
        });

        it('returns true for ICO files', () => {
            expect(isImageFile('favicon.ico')).toBe(true);
        });

        it('handles case insensitive extensions', () => {
            expect(isImageFile('PHOTO.JPG')).toBe(true);
            expect(isImageFile('IMAGE.PNG')).toBe(true);
            expect(isImageFile('ANIMATION.GIF')).toBe(true);
            expect(isImageFile('IMAGE.WEBP')).toBe(true);
            expect(isImageFile('VECTOR.SVG')).toBe(true);
        });

        it('handles mixed case extensions', () => {
            expect(isImageFile('photo.Jpg')).toBe(true);
            expect(isImageFile('image.Png')).toBe(true);
            expect(isImageFile('vector.Svg')).toBe(true);
        });

        it('handles files with paths', () => {
            expect(isImageFile('/path/to/image.jpg')).toBe(true);
            expect(isImageFile('folder/subfolder/photo.png')).toBe(true);
            expect(isImageFile('./assets/images/icon.svg')).toBe(true);
        });

        it('handles files with multiple dots', () => {
            expect(isImageFile('my.image.file.jpg')).toBe(true);
            expect(isImageFile('component.icon.svg')).toBe(true);
        });
    });

    describe('should return false for unsupported formats', () => {
        it('returns false for unsupported image formats', () => {
            expect(isImageFile('image.tiff')).toBe(false);
            expect(isImageFile('image.tif')).toBe(false);
        });

        it('returns false for non-image files', () => {
            expect(isImageFile('document.txt')).toBe(false);
```

## Overview

File located at `packages/utility/test/file.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
