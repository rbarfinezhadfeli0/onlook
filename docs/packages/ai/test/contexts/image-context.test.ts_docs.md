# Documentation: image-context.test.ts

## File Metadata
- **Path**: `packages/ai/test/contexts/image-context.test.ts`
- **Type**: TypeScript
- **Size**: 14463 bytes
- **Lines**: 371

## Source Preview

```ts
import { MessageContextType, type ImageMessageContext } from '@onlook/models';
import { describe, expect, test } from 'bun:test';
import { v4 as uuidv4 } from 'uuid';
import { ImageContext } from '../../src/contexts/classes/image';

describe('ImageContext', () => {
    const createMockImageContext = (overrides: Partial<ImageMessageContext> = {}): ImageMessageContext => ({
        type: MessageContextType.IMAGE,
        content: 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8/5+hHgAHggJ/PchI7wAAAABJRU5ErkJggg==',
        displayName: 'Screenshot.png',
        mimeType: 'image/png',
        id: uuidv4(),
        ...overrides,
    });

    describe('static properties', () => {
        test('should have correct context type', () => {
            expect(ImageContext.contextType).toBe(MessageContextType.IMAGE);
        });

        test('should have correct display name', () => {
            expect(ImageContext.displayName).toBe('Image');
        });

        test('should have an icon', () => {
            expect(ImageContext.icon).toBeDefined();
        });
    });

    describe('getPrompt', () => {
        test('should generate correct prompt format for PNG', () => {
            const context = createMockImageContext();
            const prompt = ImageContext.getPrompt(context);

            expect(prompt).toBe('[Image: image/png]');
        });

        test('should generate correct prompt format for JPEG', () => {
            const context = createMockImageContext({
                mimeType: 'image/jpeg',
                content: 'data:image/jpeg;base64,/9j/4AAQSkZJRgABAQEAYABgAAD/2wBDAAMCAgICAgMCAgIDAwMDBAYEBAQEBAgGBgUGCQgKCgkICQkKDA8MCgsOCwkJDRENDg8QEBEQCgwSExIQEw8QEBD/2wBDAQMDAwQDBAgEBAgQCwkLEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBD/wAARCAABAAEDASIAAhEBAxEB/8QAFQABAQAAAAAAAAAAAAAAAAAAAAv/xAAUEAEAAAAAAAAAAAAAAAAAAAAA/8QAFQEBAQAAAAAAAAAAAAAAAAAAAAX/xAAUEQEAAAAAAAAAAAAAAAAAAAAA/9oADAMBAAIRAxEAPwDX/9k=',
            });
            const prompt = ImageContext.getPrompt(context);

            expect(prompt).toBe('[Image: image/jpeg]');
        });

        test('should generate correct prompt format for GIF', () => {
            const context = createMockImageContext({
                mimeType: 'image/gif',
            });
            const prompt = ImageContext.getPrompt(context);

            expect(prompt).toBe('[Image: image/gif]');
        });

        test('should generate correct prompt format for WebP', () => {
            const context = createMockImageContext({
                mimeType: 'image/webp',
            });
            const prompt = ImageContext.getPrompt(context);

            expect(prompt).toBe('[Image: image/webp]');
        });

        test('should generate correct prompt format for SVG', () => {
            const context = createMockImageContext({
                mimeType: 'image/svg+xml',
                content: '<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100"><circle cx="50" cy="50" r="40" fill="red" /></svg>',
            });
            const prompt = ImageContext.getPrompt(context);

            expect(prompt).toBe('[Image: image/svg+xml]');
        });

        test('should handle unknown mime types', () => {
            const context = createMockImageContext({
                mimeType: 'image/unknown',
            });
            const prompt = ImageContext.getPrompt(context);

            expect(prompt).toBe('[Image: image/unknown]');
        });

        test('should handle empty mime type', () => {
            const context = createMockImageContext({
                mimeType: '',
            });
            const prompt = ImageContext.getPrompt(context);

            expect(prompt).toBe('[Image: ]');
        });

        test('should handle mime type with charset', () => {
            const context = createMockImageContext({
                mimeType: 'image/svg+xml; charset=utf-8',
            });
            const prompt = ImageContext.getPrompt(context);

            expect(prompt).toBe('[Image: image/svg+xml; charset=utf-8]');
```

## Overview

File located at `packages/ai/test/contexts/image-context.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
