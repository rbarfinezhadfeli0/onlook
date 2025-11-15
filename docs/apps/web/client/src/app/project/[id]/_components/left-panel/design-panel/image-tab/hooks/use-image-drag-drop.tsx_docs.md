# use-image-drag-drop.tsx

## File Metadata
- **Type**: Text file
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/image-tab/hooks/use-image-drag-drop.tsx`
- **Extension**: .tsx
- **Size**: 3,845 characters, 275 words, 113 lines
- **Language**: typescript

## Original Source

```typescript
import { useEditorEngine } from '@/components/store/editor';
import { EditorMode, InsertMode, type ImageContentData } from '@onlook/models';
import { usePostHog } from 'posthog-js/react';
import { useCallback, useState } from 'react';

export const useImageDragDrop = (onUpload?: (files: FileList) => Promise<void>) => {
    const editorEngine = useEditorEngine();
    const posthog = usePostHog();
    const [isDragging, setIsDragging] = useState(false);


    const handleDragOver = useCallback((e: React.DragEvent<HTMLDivElement>) => {
        e.preventDefault();
    }, []);

    const handleDragEnter = useCallback((e: React.DragEvent<HTMLDivElement>) => {
        e.preventDefault();
        handleDragStateChange(true, e);
    }, []);

    const handleDragLeave = useCallback((e: React.DragEvent<HTMLDivElement>) => {
        e.preventDefault();
        if (!e.currentTarget.contains(e.relatedTarget as Node)) {
            handleDragStateChange(false, e);
        }
    }, []);

    const handleDragStateChange = useCallback(
        (isDragging: boolean, e: React.DragEvent<HTMLDivElement>) => {
            const hasImage =
                e.dataTransfer.types.length > 0 &&
                Array.from(e.dataTransfer.items).some(
                    (item) =>
                        item.type.startsWith('image/') ||
                        (item.type === 'Files' && e.dataTransfer.types.includes('public.file-url')),
                );
            if (hasImage) {
                setIsDragging(isDragging);
                e.currentTarget.setAttribute('data-dragging-image', isDragging.toString());
            }
        },
        [],
    );

    const onImageDragStart = useCallback(
        (e: React.DragEvent<HTMLDivElement>, image: ImageContentData) => {
            e.dataTransfer.setData(
                'application/json',
                JSON.stringify({
                    type: 'image',
                    fileName: image.fileName,
                    content: image.content,
                    mimeType: image.mimeType,
                    originPath: image.originPath,
                }),
            );

            editorEngine.state.insertMode = InsertMode.INSERT_IMAGE;
            for (const frame of editorEngine.frames.getAll()) {
                if (!frame.view) {
                    console.error('No frame view found');
                    continue;
                }
                frame.view.style.pointerEvents = 'none';
            }
            posthog.capture('image_drag_start');
        },
        [],
    );

    const onImageMouseDown = useCallback(() => {
        editorEngine.state.insertMode = InsertMode.INSERT_IMAGE;
    }, [editorEngine.state]);

    const onImageMouseUp = useCallback(() => {
        editorEngine.state.editorMode = EditorMode.DESIGN;
        editorEngine.state.insertMode = null;
    }, [editorEngine.state]);

    const onImageDragEnd = useCallback(() => {
        for (const frame of editorEngine.frames.getAll()) {
            if (!frame.view) {
                console.error('No frame view found');
                continue;
            }
            frame.view.style.pointerEvents = 'auto';
        }
        editorEngine.state.editorMode = EditorMode.DESIGN;
    }, []);

    const handleDrop = useCallback((e: React.DragEvent<HTMLDivElement>) => {
        e.preventDefault();
        setIsDragging(false);
        e.currentTarget.removeAttribute('data-dragging-image');

        const files = e.dataTransfer.files;
        if (files.length > 0 && onUpload) {
            void onUpload(files);
        }
    }, [onUpload]);

    return {
        isDragging,
        handleDragOver,
        handleDragEnter,
        handleDragLeave,
        handleDrop,
        onImageDragStart,
        onImageMouseDown,
        onImageMouseUp,
        onImageDragEnd,
    };
}; 
```

## High-Level Overview

This file is located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/image-tab/hooks/use-image-drag-drop.tsx` in the repository structure.

This is a source code file in the main application.

## Detailed Walkthrough

### Functions/Methods

- `useImageDragDrop`

### Dependencies/Imports

- `@/components/store/editor`
- `@onlook/models`
- `posthog-js/react`
- `react`

## Usage Examples

See the source code above for implementation details.

## Performance & Security Notes

- Review this file for any security-sensitive operations
- Check for proper input validation and error handling
- Ensure no hardcoded credentials or secrets

## Related Files

This file may interact with other files in the repository. See folder documentation for context.

## Tests

Check for corresponding test files in test directories.

---
*Documentation generated by Repo Book Generator v1.0.0*
