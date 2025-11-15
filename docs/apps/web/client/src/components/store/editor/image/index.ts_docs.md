# Documentation: index.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/image/index.ts`
- **Type**: TypeScript
- **Size**: 6981 bytes
- **Lines**: 213

## Source Preview

```ts
import { type ActionTarget, type ImageContentData } from '@onlook/models';
import { convertToBase64DataUrl, getBaseName, getMimeType, isImageFile, sanitizeFilename, stripImageFolderPrefix } from '@onlook/utility';
import { makeAutoObservable } from 'mobx';
import path from 'path';
import type { EditorEngine } from '../engine';

export class ImageManager {
    private _imagePaths: string[] = [];
    private _isSelectingImage = false;
    private _selectedImage: ImageContentData | null = null;
    private _previewImage: ImageContentData | null = null;

    constructor(private editorEngine: EditorEngine) {
        makeAutoObservable(this);
    }

    init() { }

    get imagePaths() {
        return this._imagePaths;
    }

    get isSelectingImage() {
        return this._isSelectingImage;
    }

    get selectedImage() {
        return this._selectedImage;
    }

    get previewImage() {
        return this._previewImage;
    }

    setPreviewImage(image: ImageContentData | null) {
        try {
            this._previewImage = image;
            const selected = this.editorEngine.elements.selected;

            if (!selected || selected.length === 0) {
                console.warn('No elements selected to apply background image');
                return;
            }

            if (image?.originPath) {
                const url = stripImageFolderPrefix(image.originPath);
                this.editorEngine.style.updateMultiple({
                    backgroundImage: `url('/${url}')`,
                });
            } else if (this.selectedImage?.originPath) {
                const url = stripImageFolderPrefix(this.selectedImage.originPath);
                this.editorEngine.style.updateMultiple({
                    backgroundImage: `url('/${url}')`,
                });
            } else {
                this.editorEngine.style.updateMultiple({
                    backgroundImage: 'none',
                });
            }
        } catch (error) {
            console.error('Failed to set preview image:', error);
        }
    }

    setSelectedImage(image: ImageContentData | null) {
        try {
            this._selectedImage = image;

            const selected = this.editorEngine.elements.selected;

            if (!selected || selected.length === 0) {
                console.warn('No elements selected to apply background image');
                return;
            }

            if (!image?.originPath) {
                console.warn('Image origin path is missing');
                return;
            }

            try {
                const url = stripImageFolderPrefix(image.originPath);

                if (!url) {
                    throw new Error('Failed to generate relative path');
                }

                const styles = {
                    backgroundImage: `url('/${url}')`,
                };

                this.editorEngine.style.updateMultiple(styles);
            } catch (urlError) {
                console.error('Failed to process image path:', urlError);
                throw new Error('Invalid image path');
            }
        } catch (error) {
            console.error('Failed to apply background image:', error);
        }
    }
```

## Overview

File located at `apps/web/client/src/components/store/editor/image/index.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
