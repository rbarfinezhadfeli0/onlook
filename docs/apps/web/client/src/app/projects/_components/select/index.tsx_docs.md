# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/_components/select/index.tsx`
- **Type**: TypeScript
- **Size**: 25346 bytes
- **Lines**: 523

## Source Preview

```tsx
'use client';

import { useEffect, useMemo, useRef, useState } from 'react';
import { Carousel } from '../carousel';
import localforage from 'localforage';
import { AnimatePresence, motion } from 'motion/react';
import { toast } from 'sonner';

import type { Project } from '@onlook/models';
import { STORAGE_BUCKETS, Tags } from '@onlook/constants';
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';

import { api } from '@/trpc/react';
import { useCreateBlankProject } from '@/hooks/use-create-blank-project';
import { getFileUrlFromStorage } from '@/utils/supabase/client';
import { Templates } from '../templates';
import { TemplateModal } from '../templates/template-modal';
import { HighlightText } from './highlight-text';
import { MasonryLayout } from './masonry-layout';
import { ProjectCard } from './project-card';
import { SquareProjectCard } from './square-project-card';

const STARRED_TEMPLATES_KEY = 'onlook_starred_templates';

export const SelectProject = ({ externalSearchQuery }: { externalSearchQuery?: string } = {}) => {
    // Hooks
    const utils = api.useUtils();
    const { data: user } = api.user.get.useQuery();
    const { data: fetchedProjects, isLoading, refetch } = api.project.list.useQuery();
    const { mutateAsync: removeTag } = api.project.removeTag.useMutation();
    const { handleStartBlankProject, isCreatingProject } = useCreateBlankProject();

    // Search and filters
    const [internalQuery] = useState('');
    const [debouncedSearchQuery, setDebouncedSearchQuery] = useState('');
    const searchQuery = externalSearchQuery ?? internalQuery;
    const [filesOrderBy, setFilesOrderBy] = useState<'Newest first' | 'Oldest first'>(
        'Newest first',
    );
    const [filesSortBy, setFilesSortBy] = useState<'Alphabetical' | 'Date created' | 'Last viewed'>(
        'Last viewed',
    );

    // Settings
    const [isSettingsDropdownOpen, setIsSettingsDropdownOpen] = useState(false);
    const settingsDropdownRef = useRef<HTMLDivElement>(null);
    const [layoutMode, setLayoutMode] = useState<'masonry' | 'grid'>('masonry');
    const [spacing] = useState<number>(24);

    // Templates
    const projects =
        fetchedProjects?.filter((project) => !project.metadata.tags.includes(Tags.TEMPLATE)) ?? [];
    const templateProjects =
        fetchedProjects?.filter((project) => project.metadata.tags.includes(Tags.TEMPLATE)) ?? [];
    const shouldShowTemplate = templateProjects.length > 0;
    const [selectedTemplate, setSelectedTemplate] = useState<Project | null>(null);
    const [isTemplateModalOpen, setIsTemplateModalOpen] = useState(false);
    const [starredTemplates, setStarredTemplates] = useState<Set<string>>(new Set());

    // Load starred templates from storage
    const loadStarredTemplates = async () => {
        try {
            const saved = await localforage.getItem<string[]>(STARRED_TEMPLATES_KEY);
            if (saved && Array.isArray(saved)) {
                setStarredTemplates(new Set(saved));
            }
        } catch (error) {
            console.error('Failed to load starred templates:', error);
        }
    };

    // Save starred templates to storage
    const saveStarredTemplates = async (templateIds: Set<string>) => {
        try {
            await localforage.setItem(STARRED_TEMPLATES_KEY, Array.from(templateIds));
        } catch (error) {
            console.error('Failed to save starred templates:', error);
        }
    };

    const handleTemplateClick = (project: Project) => {
        setSelectedTemplate(project);
        setIsTemplateModalOpen(true);
    };

    const handleCloseTemplateModal = () => {
        setIsTemplateModalOpen(false);
        setSelectedTemplate(null);
    };

    const handleToggleStar = (templateId: string) => {
        setStarredTemplates((prev) => {
            const newStarred = new Set(prev);
            if (newStarred.has(templateId)) {
                newStarred.delete(templateId);
            } else {
                newStarred.add(templateId);
            }
            // Save to storage asynchronously
```

## Overview

File located at `apps/web/client/src/app/projects/_components/select/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
