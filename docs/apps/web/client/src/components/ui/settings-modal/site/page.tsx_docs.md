# Documentation: page.tsx

## File Metadata
- **Path**: `apps/web/client/src/components/ui/settings-modal/site/page.tsx`
- **Type**: TypeScript
- **Size**: 5329 bytes
- **Lines**: 139

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { api } from '@/trpc/react';
import { DefaultSettings } from '@onlook/constants';
import { type PageMetadata } from '@onlook/models';
import { Icons } from '@onlook/ui/icons';
import { toast } from '@onlook/ui/sonner';
import { createSecureUrl } from '@onlook/utility';
import { useState } from 'react';
import { MetadataForm } from './metadata-form';
import { useMetadataForm } from './use-metadata-form';

export const PageTab = ({ metadata, path }: { metadata?: PageMetadata; path: string }) => {
    const editorEngine = useEditorEngine();
    const { data: project } = api.project.get.useQuery({ projectId: editorEngine.projectId });
    const { data: domains } = api.domain.getAll.useQuery({ projectId: editorEngine.projectId });
    const baseUrl = domains?.published?.url ?? domains?.preview?.url;

    const {
        title,
        titleObject,
        description,
        isDirty,
        uploadedImage,
        isSimpleTitle,
        handleTitleChange,
        handleTitleTemplateChange,
        handleTitleAbsoluteChange,
        handleDescriptionChange,
        handleImageSelect,
        handleDiscard,
        setIsDirty,
        getFinalTitleMetadata,
    } = useMetadataForm({
        initialMetadata: metadata,
    });

    const [isSaving, setIsSaving] = useState(false);

    const handleSave = async () => {
        if (!project) {
            return;
        }
        setIsSaving(true);
        try {
            const url = createSecureUrl(baseUrl);
            const finalTitle = getFinalTitleMetadata();
            const siteTitle = typeof finalTitle === 'string' ? finalTitle : finalTitle.absolute ?? finalTitle.default ?? '';

            const updatedMetadata: PageMetadata = {
                ...metadata,
                title: finalTitle,
                description,
                openGraph: {
                    ...metadata?.openGraph,
                    title: siteTitle,
                    description: description,
                    url: url,
                    siteName: siteTitle,
                    type: 'website',
                },
            };

            if (!metadata?.metadataBase) {
                if (url) {
                    updatedMetadata.metadataBase = new URL(url);
                }
            }

            if (uploadedImage) {
                let imagePath;
                try {
                    await editorEngine.image.upload(uploadedImage, DefaultSettings.IMAGE_FOLDER);
                    imagePath = `/${uploadedImage.name}`;
                } catch (error) {
                    console.log(error);
                    return;
                }
                updatedMetadata.openGraph = {
                    ...updatedMetadata.openGraph,
                    images: [
                        {
                            url: imagePath,
                            width: 1200,
                            height: 630,
                            alt: siteTitle,
                        },
                    ],
                    type: 'website',
                };
            }

            await editorEngine.pages.updateMetadataPage(path, updatedMetadata);
            setIsDirty(false);
            toast.success('Page metadata has been updated successfully.');
        } catch (error) {
            console.error('Failed to update metadata:', error);
            toast.error('Failed to update page metadata. Please try again.');
        } finally {
            setIsSaving(false);
        }
```

## Overview

File located at `apps/web/client/src/components/ui/settings-modal/site/page.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
