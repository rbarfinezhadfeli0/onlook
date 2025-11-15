# Documentation: select-presentation.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/_components/select-presentation.tsx`
- **Type**: TypeScript
- **Size**: 26016 bytes
- **Lines**: 532

## Source Preview

```tsx
'use client';

import { useEffect, useMemo, useRef, useState } from 'react';
import { Carousel } from './carousel';
import { AnimatePresence, motion } from 'motion/react';

import type { Project } from '@onlook/models';
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';

import { Templates } from './templates';
import { TemplateModalPresentation } from './templates/template-modal-presentation';
import { HighlightText } from './select/highlight-text';
import { MasonryLayout } from './select/masonry-layout';
import { ProjectCardPresentation } from './select/project-card-presentation';
import { SquareProjectCardPresentation } from './select/square-project-card-presentation';

interface SelectProjectPresentationProps {
    /** All projects including templates */
    allProjects?: Project[];
    /** Whether projects are loading */
    isLoading?: boolean;
    /** Search query from parent */
    externalSearchQuery?: string;
    /** Whether a project is being created */
    isCreatingProject?: boolean;
    /** Callback to create blank project */
    onCreateBlank?: () => void;
    /** Starred template IDs */
    starredTemplateIds?: Set<string>;
    /** Callback to toggle template star */
    onToggleStar?: (templateId: string) => void;
    /** Callback to unmark template */
    onUnmarkTemplate?: (projectId: string) => void;
    /** Callback when project needs refetch */
    onRefetch?: () => void;
    /** Current user */
    user?: { id: string; email: string | null } | null;
    /** Callback when a project is clicked/edited */
    onProjectClick?: (project: Project) => void;
    /** Callback when rename project is clicked */
    onRenameProject?: (project: Project) => void;
    /** Callback when clone project is clicked */
    onCloneProject?: (project: Project) => void;
    /** Callback when toggle template is clicked */
    onToggleTemplate?: (project: Project) => void;
    /** Callback when delete project is clicked */
    onDeleteProject?: (project: Project) => void;
    /** Callback when template is used */
    onUseTemplate?: (templateId: string) => void;
    /** Callback when template preview is clicked */
    onPreviewTemplate?: (templateId: string) => void;
    /** Callback when template edit is clicked */
    onEditTemplate?: (templateId: string) => void;
}

/**
 * SelectProjectPresentation - Pure presentational version of SelectProject component.
 * Receives all data as props instead of using tRPC/context hooks.
 */
// Helper function to resolve image URL from project metadata
const getImageUrl = (project: Project): string | null => {
    const preview = project.metadata?.previewImg;
    if (!preview) return null;
    if (preview.type === 'url' && preview.url) {
        return preview.url;
    }
    // For storage paths, return null - stories should use type: 'url'
    return null;
};

export const SelectProjectPresentation = ({
    allProjects = [],
    isLoading = false,
    externalSearchQuery = '',
    isCreatingProject = false,
    onCreateBlank,
    starredTemplateIds = new Set(),
    onToggleStar,
    onUnmarkTemplate,
    onRefetch,
    user,
    onProjectClick,
    onRenameProject,
    onCloneProject,
    onToggleTemplate,
    onDeleteProject,
    onUseTemplate,
    onPreviewTemplate,
    onEditTemplate,
}: SelectProjectPresentationProps) => {
    // Search and filters
    const [debouncedSearchQuery, setDebouncedSearchQuery] = useState('');
    const searchQuery = externalSearchQuery;
    const [filesOrderBy, setFilesOrderBy] = useState<'Newest first' | 'Oldest first'>(
        'Newest first',
    );
    const [filesSortBy, setFilesSortBy] = useState<'Alphabetical' | 'Date created' | 'Last viewed'>(
        'Last viewed',
    );
```

## Overview

File located at `apps/web/client/src/app/projects/_components/select-presentation.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
