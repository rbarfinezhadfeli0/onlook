# Documentation: create.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/hero/create.tsx`
- **Type**: TypeScript
- **Size**: 18709 bytes
- **Lines**: 422

## Source Preview

```tsx
'use client';

import { useAuthContext } from '@/app/auth/auth-context';
import { ImagePill } from '@/app/project/[id]/_components/right-panel/chat-tab/context-pills/image-pill';
import { validateImageLimit } from '@/app/project/[id]/_components/right-panel/chat-tab/context-pills/helpers';
import { useCreateManager } from '@/components/store/create';
import { Routes } from '@/utils/constants';
import { MessageContextType, type ImageMessageContext, type User } from '@onlook/models';
import { Button } from '@onlook/ui/button';
import { Card, CardContent, CardHeader } from '@onlook/ui/card';
import { Icons } from '@onlook/ui/icons';
import { toast } from '@onlook/ui/sonner';
import { Textarea } from '@onlook/ui/textarea';
import { Tooltip, TooltipContent, TooltipPortal, TooltipTrigger } from '@onlook/ui/tooltip';
import { cn } from '@onlook/ui/utils';
import { compressImageInBrowser } from '@onlook/utility';
import localforage from 'localforage';
import { observer } from 'mobx-react-lite';
import { AnimatePresence } from 'motion/react';
import { useRouter } from 'next/navigation';
import { useEffect, useRef, useState } from 'react';
import { v4 as uuidv4 } from 'uuid';

const SAVED_INPUT_KEY = 'create-input';
interface CreateInputContext {
    prompt: string;
    images: ImageMessageContext[];
    timestamp: number;
}

export const Create = observer(({
    cardKey,
    isCreatingProject,
    setIsCreatingProject,
    user,
}: {
    cardKey: number,
    isCreatingProject: boolean,
    setIsCreatingProject: (isCreatingProject: boolean) => void,
    user: User | null,
}) => {
    const createManager = useCreateManager();
    const router = useRouter();
    const imageRef = useRef<HTMLInputElement>(null);

    const { setIsAuthModalOpen } = useAuthContext();
    const textareaRef = useRef<HTMLTextAreaElement>(null);
    const [inputValue, setInputValue] = useState<string>('');
    const [isDragging, setIsDragging] = useState(false);
    const [selectedImages, setSelectedImages] = useState<ImageMessageContext[]>([]);
    const [imageTooltipOpen, setImageTooltipOpen] = useState(false);
    const [isHandlingFile, setIsHandlingFile] = useState(false);
    const isInputInvalid = !inputValue || inputValue.trim().length < 10;
    const [isComposing, setIsComposing] = useState(false);

    // Restore draft from localStorage if exists
    useEffect(() => {
        const getDraft = async () => {
            const draft = await localforage.getItem<CreateInputContext>(SAVED_INPUT_KEY);
            if (draft) {
                try {
                    const { prompt, images } = draft;
                    // Only restore if draft is less than 1 hour old
                    setInputValue(prompt);
                    setSelectedImages(images);

                    // Clear the draft after restoring
                    await localforage.removeItem(SAVED_INPUT_KEY);
                } catch (error) {
                    console.error('Error restoring draft:', error);
                }
            }
        };
        getDraft();
    }, []);

    const handleSubmit = async () => {
        if (isInputInvalid) {
            console.warn('Input is too short');
            return;
        }
        createProject(inputValue, selectedImages);
    };

    const createProject = async (prompt: string, images: ImageMessageContext[]) => {
        if (!user?.id) {
            console.error('No user ID found');

            const createInputContext: CreateInputContext = {
                prompt,
                images,
                timestamp: Date.now()
            };
            localforage.setItem(SAVED_INPUT_KEY, createInputContext);
            // Open the auth modal
            setIsAuthModalOpen(true);
            return;
        }

        setIsCreatingProject(true);
```

## Overview

File located at `apps/web/client/src/app/_components/hero/create.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
