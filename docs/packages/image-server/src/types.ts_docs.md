# Documentation: types.ts

## File Metadata
- **Path**: `packages/image-server/src/types.ts`
- **Type**: TypeScript
- **Size**: 637 bytes
- **Lines**: 25

## Source Preview

```ts
// Shared types for image compression utilities
export type SupportedFormat = 'jpeg' | 'png' | 'webp' | 'avif';

export interface CompressionOptions {
    quality?: number;
    width?: number;
    height?: number;
    format?: SupportedFormat | 'auto';
    progressive?: boolean;
    mozjpeg?: boolean;
    effort?: number;
    compressionLevel?: number;
    keepAspectRatio?: boolean;
    withoutEnlargement?: boolean;
}

export interface CompressionResult {
    success: boolean;
    originalSize?: number;
    compressedSize?: number;
    compressionRatio?: number;
    outputPath?: string;
    buffer?: Buffer;
    error?: string;
}
```

## Overview

File located at `packages/image-server/src/types.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
