# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/brand-tab/font-panel/index.tsx`
- **Type**: TypeScript
- **Size**: 14798 bytes
- **Lines**: 316

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { VARIANTS } from '@onlook/fonts';
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';
import { Input } from '@onlook/ui/input';
import debounce from 'lodash/debounce';
import { observer } from 'mobx-react-lite';
import { useCallback, useEffect, useRef, useState } from 'react';
import { toast } from 'sonner';
import { FontFamily } from './font-family';
import type { FontFile } from './font-files';
import UploadModal from './upload-modal';

const FontPanel = observer(() => {
    const [searchQuery, setSearchQuery] = useState('');
    const [isLoading, setIsLoading] = useState(false);
    const inputRef = useRef<HTMLInputElement>(null);
    const [isUploadModalOpen, setIsUploadModalOpen] = useState(false);

    const editorEngine = useEditorEngine();
    const fontManager = editorEngine.font;

    const handleClose = () => {
        editorEngine.state.brandTab = null;
    };

    const handleUploadFont = () => {
        setIsUploadModalOpen(true);
    };

    // TODO: use file system like code tab
    useEffect(() => {
        editorEngine.font.init();
    }, [editorEngine.activeSandbox.session.provider]);

    const handleFontUpload = async (fonts: FontFile[]) => {
        try {
            const success = await fontManager.uploadFonts(fonts);
            if (success) {
                toast.success('Fonts uploaded successfully');
            } else {
                toast.error('Failed to upload fonts');
            }
            return success;
        } catch (error) {
            console.error('Font upload failed:', error);
            toast.error('Failed to upload fonts', {
                description: error instanceof Error ? error.message : 'Unknown error',
            });
            return false;
        }
    };

    const performSearch = useCallback(
        async (value: string) => {
            if (value.length > 0) {
                setIsLoading(true);
                try {
                    await fontManager.searchFonts(value);
                } catch (error) {
                    console.error('Failed to search fonts:', error);
                    toast.error('Failed to search fonts', {
                        description: error instanceof Error ? error.message : 'Unknown error',
                    });
                } finally {
                    setIsLoading(false);
                }
            }
        },
        [fontManager],
    );

    const debouncedSearch = useCallback(
        debounce((value: string) => {
            performSearch(value);
        }, 300),
        [performSearch],
    );

    useEffect(() => {
        return () => {
            debouncedSearch.cancel();
        };
    }, [debouncedSearch]);

    const handleSearch = (value: string) => {
        setSearchQuery(value);
        debouncedSearch(value);
    };

    const handleKeyDown = (e: React.KeyboardEvent) => {
        if (e.key === 'Escape') {
            setSearchQuery('');
            inputRef.current?.blur();
        }
    };

    const handleLoadMore = async () => {
        if (isLoading || !fontManager.hasMoreFonts) {
            return;
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/design-panel/brand-tab/font-panel/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
