# Documentation: image-references.test.ts

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/image-tab/utils/image-references.test.ts`
- **Type**: TypeScript
- **Size**: 11402 bytes
- **Lines**: 374

## Source Preview

```ts
import { describe, expect, it } from 'bun:test';
import { updateImageReferences } from './image-references';

describe('updateImageReferences', () => {
    it('should update src attribute in img tag', async () => {
        const content = `
export function Component() {
    return <img src="/images/old-image.jpg" alt="test" />;
}
`;
        const result = await updateImageReferences(
            content,
            '/images/old-image.jpg',
            '/images/new-image.jpg'
        );
        expect(result).toContain('src="/images/new-image.jpg"');
        expect(result).not.toContain('old-image.jpg');
    });

    it('should update backgroundImage in style prop', async () => {
        const content = `
export function Component() {
    return <div style={{ backgroundImage: "url('/assets/hero.jpg')" }} />;
}
`;
        const result = await updateImageReferences(
            content,
            '/assets/hero.jpg',
            '/assets/new-hero.jpg'
        );
        expect(result).toContain("url('/assets/new-hero.jpg')");
        expect(result).not.toContain("'/assets/hero.jpg'");
    });

    it('should update multiple references in the same file', async () => {
        const content = `
export function Component() {
    return (
        <div>
            <img src="/images/logo.png" />
            <img src="/images/logo.png" alt="Logo" />
        </div>
    );
}
`;
        const result = await updateImageReferences(
            content,
            '/images/logo.png',
            '/images/new-logo.png'
        );
        expect(result).toContain('src="/images/new-logo.png"');
        expect(result).not.toContain('"/images/logo.png"');
    });

    it('should not modify content if no references found', async () => {
        const content = `
export function Component() {
    return <div>No images here</div>;
}
`;
        const result = await updateImageReferences(
            content,
            '/images/old-image.jpg',
            '/images/new-image.jpg'
        );
        expect(result).toBe(content);
    });

    it('should handle Image component from next/image', async () => {
        const content = `
import Image from 'next/image';

export function Component() {
    return <Image src="/photos/sunset.jpg" alt="Sunset" width={500} height={300} />;
}
`;
        const result = await updateImageReferences(
            content,
            '/photos/sunset.jpg',
            '/photos/sunrise.jpg'
        );
        expect(result).toContain('src="/photos/sunrise.jpg"');
        expect(result).not.toContain('sunset.jpg');
    });

    it('should update only the filename when using just filename', async () => {
        const content = `
export function Component() {
    return <img src="photo.jpg" alt="test" />;
}
`;
        const result = await updateImageReferences(
            content,
            'photo.jpg',
            'new-photo.jpg'
        );
        expect(result).toContain('src="new-photo.jpg"');
        expect(result).not.toContain('"photo.jpg"');
    });
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/image-tab/utils/image-references.test.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
