# Documentation: template-modal.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/_components/templates/template-modal.tsx`
- **Type**: TypeScript
- **Size**: 11679 bytes
- **Lines**: 264

## Source Preview

```tsx
"use client";

import { useAuthContext } from '@/app/auth/auth-context';
import { api } from '@/trpc/react';
import { LocalForageKeys, Routes } from '@/utils/constants';
import { getSandboxPreviewUrl } from '@onlook/constants';
import type { Project, User } from '@onlook/models';
import { Button } from '@onlook/ui/button';
import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuItem,
    DropdownMenuSeparator,
    DropdownMenuTrigger
} from '@onlook/ui/dropdown-menu';
import { Icons } from '@onlook/ui/icons';
import { Tooltip, TooltipContent, TooltipTrigger } from '@onlook/ui/tooltip';
import localforage from 'localforage';
import { AnimatePresence, motion } from "motion/react";
import { useRouter } from 'next/navigation';
import { useState } from 'react';
import { toast } from 'sonner';
import { LazyImage } from "./lazy-image";

interface TemplateModalProps {
    isOpen: boolean;
    onClose: () => void;
    title: string;
    description: string;
    image: string | null;
    isNew?: boolean;
    isStarred?: boolean;
    onToggleStar?: () => void;
    templateProject: Project;
    onUnmarkTemplate?: () => void;
    user?: User | null;
}

export function TemplateModal({
    isOpen,
    onClose,
    title,
    description,
    image,
    isNew = false,
    isStarred = false,
    onToggleStar,
    templateProject,
    onUnmarkTemplate,
    user,
}: TemplateModalProps) {
    const { mutateAsync: forkTemplate } = api.project.fork.useMutation();
    const { data: branches } = api.branch.getByProjectId.useQuery({ projectId: templateProject.id, onlyDefault: true });
    const { setIsAuthModalOpen } = useAuthContext();
    const [isCreatingProject, setIsCreatingProject] = useState(false);
    const router = useRouter();

    const handleUseTemplate = async () => {
        if (!user?.id) {
            await localforage.setItem(LocalForageKeys.RETURN_URL, window.location.pathname);
            setIsAuthModalOpen(true);
            return;
        }

        if (!templateProject) {
            toast.error('Template data not available');
            return;
        }

        setIsCreatingProject(true);
        try {
            const newProject = await forkTemplate({
                projectId: templateProject.id,
            });

            if (newProject) {
                toast.success(`Created new project from ${title} template!`);
                onClose();
                router.push(`${Routes.PROJECT}/${newProject.id}`);
            }
        } catch (error) {
            console.error('Error creating project from template:', error);
            const errorMessage = error instanceof Error ? error.message : String(error);

            if (errorMessage.includes('502') || errorMessage.includes('sandbox')) {
                toast.error('Sandbox service temporarily unavailable', {
                    description: 'Please try again in a few moments. Our servers may be experiencing high load.',
                });
            } else {
                toast.error('Failed to create project from template', {
                    description: errorMessage,
                });
            }
        } finally {
            setIsCreatingProject(false);
        }
    };

    const handlePreviewTemplate = () => {
        if (!branches || branches.length === 0 || !branches[0]?.sandbox.id) {
```

## Overview

File located at `apps/web/client/src/app/projects/_components/templates/template-modal.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
