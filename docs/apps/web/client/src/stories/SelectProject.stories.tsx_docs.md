# Documentation: SelectProject.stories.tsx

## File Metadata
- **Path**: `apps/web/client/src/stories/SelectProject.stories.tsx`
- **Type**: TypeScript
- **Size**: 12142 bytes
- **Lines**: 505

## Source Preview

```tsx
import type { Meta, StoryObj } from '@storybook/react';
import { SelectProjectPresentation } from '@/app/projects/_components/select-presentation';
import type { Project } from '@onlook/models';
import { fn } from '@storybook/test';

/**
 * SelectProject displays the main project selection interface with recent projects carousel,
 * templates section, and a full projects grid/masonry layout.
 */
const meta = {
  title: 'Projects/SelectProject',
  component: SelectProjectPresentation,
  parameters: {
    layout: 'fullscreen',
    backgrounds: {
      default: 'dark',
    },
  },
  tags: ['autodocs'],
  argTypes: {
    isLoading: {
      control: 'boolean',
      description: 'Whether projects are loading',
    },
    externalSearchQuery: {
      control: 'text',
      description: 'Search query from parent component',
    },
    isCreatingProject: {
      control: 'boolean',
      description: 'Whether a project is being created',
    },
  },
} satisfies Meta<typeof SelectProjectPresentation>;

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

// Create a set of diverse mock projects
const mockProjects: Project[] = [
  createMockProject({
    name: 'E-commerce Dashboard',
    metadata: {
      createdAt: new Date('2024-01-15'),
      updatedAt: new Date('2024-11-03'),
      previewImg: {
        type: 'url',
        url: 'https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=800&q=80',
        updatedAt: new Date(),
      },
      description: 'Modern admin dashboard for online store',
      tags: ['react', 'typescript', 'tailwind'],
    },
  }),
  createMockProject({
    name: 'Portfolio Website',
    metadata: {
      createdAt: new Date('2024-02-20'),
      updatedAt: new Date('2024-11-02'),
      previewImg: {
        type: 'url',
        url: 'https://images.unsplash.com/photo-1507238691740-187a5b1d37b8?w=800&q=80',
        updatedAt: new Date(),
      },
      description: 'Personal portfolio with blog',
      tags: ['next.js', 'blog'],
    },
  }),
  createMockProject({
    name: 'Landing Page',
    metadata: {
      createdAt: new Date('2024-03-10'),
      updatedAt: new Date('2024-11-01'),
      previewImg: {
        type: 'url',
        url: 'https://images.unsplash.com/photo-1547658719-da2b51169166?w=800&q=80',
        updatedAt: new Date(),
      },
      description: 'Marketing site for SaaS product',
      tags: ['marketing', 'saas'],
    },
  }),
```

## Overview

File located at `apps/web/client/src/stories/SelectProject.stories.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
