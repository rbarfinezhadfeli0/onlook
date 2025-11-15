# Documentation: ProjectsPage.stories.tsx

## File Metadata
- **Path**: `apps/web/client/src/stories/ProjectsPage.stories.tsx`
- **Type**: TypeScript
- **Size**: 10521 bytes
- **Lines**: 419

## Source Preview

```tsx
import type { Meta, StoryObj } from '@storybook/react';
import { TopBarPresentation } from '@/app/projects/_components/top-bar-presentation';
import { SelectProjectPresentation } from '@/app/projects/_components/select-presentation';
import type { Project, User } from '@onlook/models';
import { fn } from '@storybook/test';
import { useState } from 'react';

/**
 * ProjectsPageComposed - Full projects page combining TopBar and SelectProject.
 * This demonstrates the complete page layout and interactions.
 */
const ProjectsPageComposed = ({
  user,
  projects,
  isLoading,
  isCreatingProject,
}: {
  user?: User | null;
  projects: Project[];
  isLoading: boolean;
  isCreatingProject: boolean;
}) => {
  const [searchQuery, setSearchQuery] = useState('');

  return (
    <div className="w-screen h-screen flex flex-col">
      <TopBarPresentation
        user={user}
        searchQuery={searchQuery}
        onSearchChange={setSearchQuery}
        recentSearches={['dashboard', 'admin', 'portfolio']}
        isCreatingProject={isCreatingProject}
        onCreateBlank={fn()}
        onImport={fn()}
        homeRoute="/"
      />
      <div className="flex justify-center w-full h-full overflow-y-auto overflow-x-visible">
        <SelectProjectPresentation
          allProjects={projects}
          isLoading={isLoading}
          externalSearchQuery={searchQuery}
          isCreatingProject={isCreatingProject}
          onCreateBlank={fn()}
          starredTemplateIds={new Set()}
          onToggleStar={fn()}
          onUnmarkTemplate={fn()}
          onRefetch={fn()}
          onProjectClick={fn()}
          onRenameProject={fn()}
          onCloneProject={fn()}
          onToggleTemplate={fn()}
          onDeleteProject={fn()}
          onUseTemplate={fn()}
          onPreviewTemplate={fn()}
          onEditTemplate={fn()}
          user={user}
        />
      </div>
    </div>
  );
};

/**
 * ProjectsPage - Full page view demonstrating the complete projects interface.
 */
const meta = {
  title: 'Pages/ProjectsPage',
  component: ProjectsPageComposed,
  parameters: {
    layout: 'fullscreen',
    backgrounds: {
      default: 'dark',
    },
  },
  tags: ['autodocs'],
} satisfies Meta<typeof ProjectsPageComposed>;

export default meta;
type Story = StoryObj<typeof meta>;

// Helper to create mock projects
const createMockProject = (overrides?: Partial<Project>): Project => ({
  id: crypto.randomUUID(),
  name: 'Project Name',
  metadata: {
    createdAt: new Date('2024-01-01'),
    updatedAt: new Date('2024-11-01'),
    previewImg: {
      type: 'url',
      url: 'https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=800&q=80',
      updatedAt: new Date(),
    },
    description: 'Project description',
    tags: [],
  },
  ...overrides,
});

// Mock user
const mockUser: User = {
```

## Overview

File located at `apps/web/client/src/stories/ProjectsPage.stories.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
