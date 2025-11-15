# Documentation: image.test.ts

## File Metadata
- **Path**: `packages/utility/test/image.test.ts`
- **Type**: TypeScript
- **Size**: 8596 bytes
- **Lines**: 232

## Source Preview

```ts
import { describe, expect, it } from 'bun:test';
import { addImageFolderPrefix, stripImageFolderPrefix, urlToRelativePath } from '../src/image';

describe('addImageFolderPrefix', () => {
    describe('with regular file paths', () => {
        it('converts relative path to absolute path', () => {
            expect(addImageFolderPrefix('images/photo.jpg')).toBe('public/images/photo.jpg');
        });

        it('converts web-relative path to absolute path', () => {
            expect(addImageFolderPrefix('/images/photo.jpg')).toBe('public/images/photo.jpg');
        });

        it('handles nested directory paths', () => {
            expect(addImageFolderPrefix('/images/subfolder/photo.jpg')).toBe(
                'public/images/subfolder/photo.jpg',
            );
        });

        it('returns absolute path as-is when already absolute', () => {
            expect(addImageFolderPrefix('public/images/photo.jpg')).toBe('public/images/photo.jpg');
        });

        it('handles paths with public prefix correctly', () => {
            expect(addImageFolderPrefix('public/images/subfolder/photo.jpg')).toBe(
                'public/images/subfolder/photo.jpg',
            );
        });
    });

    describe('with CSS url() functions (non-URLs)', () => {
        it('treats url() without full URL as path and adds public prefix', () => {
            expect(addImageFolderPrefix('url("/images/photo.jpg")')).toBe(
                'public/images/photo.jpg',
            );
        });

        it('treats url() with single quotes as path and adds public prefix', () => {
            expect(addImageFolderPrefix("url('/images/photo.jpg')")).toBe(
                'public/images/photo.jpg',
            );
        });

        it('treats url() without quotes as path and adds public prefix', () => {
            expect(addImageFolderPrefix('url(/images/photo.jpg)')).toBe('public/images/photo.jpg');
        });

        it('handles url() with spaces', () => {
            expect(addImageFolderPrefix('url( "/images/photo.jpg" )')).toBe(
                'public/images/photo.jpg',
            );
        });

        it('handles nested directory paths in url()', () => {
            expect(addImageFolderPrefix('url("/images/subfolder/photo.jpg")')).toBe(
                'public/images/subfolder/photo.jpg',
            );
        });
    });

    describe('with full URLs in url() functions', () => {
        it('extracts pathname from full URL', () => {
            expect(addImageFolderPrefix('url("https://example.com/images/photo.jpg")')).toBe(
                'public/images/photo.jpg',
            );
        });

        it('handles localhost URLs', () => {
            expect(addImageFolderPrefix('url("http://localhost:3000/images/photo.jpg")')).toBe(
                'public/images/photo.jpg',
            );
        });

        it('handles CodeSandbox URLs', () => {
            expect(addImageFolderPrefix('url("https://xxx-3000.csb.app/images/photo.jpg")')).toBe(
                'public/images/photo.jpg',
            );
        });

        it('handles URLs with query parameters', () => {
            expect(addImageFolderPrefix('url("https://example.com/images/photo.jpg?v=1")')).toBe(
                'public/images/photo.jpg',
            );
        });

        it('handles URLs with fragments', () => {
            expect(
                addImageFolderPrefix('url("https://example.com/images/photo.jpg#section")'),
            ).toBe('public/images/photo.jpg');
        });
    });

    describe('edge cases', () => {
        it('handles empty string', () => {
            expect(addImageFolderPrefix('')).toBe('');
        });

        it('handles single slash', () => {
            expect(addImageFolderPrefix('/')).toBe('');
        });
```

## Overview

File located at `packages/utility/test/image.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
