# Documentation: ProjectCard.stories.tsx

## File Metadata
- **Path**: `apps/web/client/src/stories/ProjectCard.stories.tsx`
- **Type**: TypeScript
- **Size**: 7397 bytes
- **Lines**: 289

## Source Preview

```tsx
import type { Meta, StoryObj } from '@storybook/react';
import { ProjectCard } from '@/app/projects/_components/select/project-card';
import { HighlightText } from '@/app/projects/_components/select/highlight-text';
import type { Project } from '@onlook/models';

/**
 * ProjectCard displays individual project information with hover effects,
 * preview images, and interactive elements like edit and settings buttons.
 */
const meta = {
  title: 'Projects/ProjectCard',
  component: ProjectCard,
  parameters: {
    layout: 'padded',
    backgrounds: {
      default: 'dark',
    },
  },
  tags: ['autodocs'],
  decorators: [
    (Story) => (
      <div className="max-w-md">
        <Story />
      </div>
    ),
  ],
  argTypes: {
    aspectRatio: {
      control: 'select',
      options: ['aspect-[4/2.6]', 'aspect-[4/2.8]', 'aspect-square', 'aspect-video'],
      description: 'The aspect ratio of the card',
    },
    searchQuery: {
      control: 'text',
      description: 'Search query to highlight in project name and description',
    },
  },
} satisfies Meta<typeof ProjectCard>;

export default meta;
type Story = StoryObj<typeof meta>;

// Helper function to create mock projects
const createMockProject = (overrides?: Partial<Project>): Project => ({
  id: 'proj-123',
  name: 'E-commerce Dashboard',
  metadata: {
    createdAt: new Date('2024-01-15'),
    updatedAt: new Date('2024-11-01'),
    previewImg: {
      type: 'url',
      url: 'https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=800&q=80',
      updatedAt: new Date('2024-11-01'),
    },
    description: 'Modern dashboard for managing online store',
    tags: ['react', 'next.js', 'tailwind'],
  },
  ...overrides,
});

// Mock refetch function
const mockRefetch = () => {
  console.log('Refetch triggered');
};

/**
 * Default project card with image preview
 */
export const Default: Story = {
  args: {
    project: createMockProject(),
    refetch: mockRefetch,
    aspectRatio: 'aspect-[4/2.6]',
    searchQuery: '',
    HighlightText,
  },
};

/**
 * Project card without a preview image
 */
export const NoImage: Story = {
  args: {
    project: createMockProject({
      name: 'New Blank Project',
      metadata: {
        createdAt: new Date('2024-11-04'),
        updatedAt: new Date('2024-11-04'),
        previewImg: null,
        description: 'Fresh project ready for development',
        tags: ['blank'],
      },
    }),
    refetch: mockRefetch,
    aspectRatio: 'aspect-[4/2.6]',
    HighlightText,
  },
};

/**
```

## Overview

File located at `apps/web/client/src/stories/ProjectCard.stories.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
