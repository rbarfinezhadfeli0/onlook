# Documentation: TopBar.stories.tsx

## File Metadata
- **Path**: `apps/web/client/src/stories/TopBar.stories.tsx`
- **Type**: TypeScript
- **Size**: 4698 bytes
- **Lines**: 232

## Source Preview

```tsx
import type { Meta, StoryObj } from '@storybook/react';
import { TopBarPresentation } from '@/app/projects/_components/top-bar-presentation';
import type { User } from '@onlook/models';
import { fn } from '@storybook/test';

/**
 * TopBar displays the main navigation bar with logo, search, create dropdown, and user avatar.
 */
const meta = {
  title: 'Projects/TopBar',
  component: TopBarPresentation,
  parameters: {
    layout: 'fullscreen',
    backgrounds: {
      default: 'dark',
    },
  },
  tags: ['autodocs'],
  argTypes: {
    user: {
      description: 'Current user data',
    },
    searchQuery: {
      control: 'text',
      description: 'Current search query',
    },
    isCreatingProject: {
      control: 'boolean',
      description: 'Whether a project is being created',
    },
    recentSearches: {
      control: 'object',
      description: 'Array of recent search queries',
    },
  },
} satisfies Meta<typeof TopBarPresentation>;

export default meta;
type Story = StoryObj<typeof meta>;

// Mock user data
const mockUser: User = {
  id: 'user-123',
  firstName: 'Jane',
  lastName: 'Doe',
  displayName: 'Jane Doe',
  email: 'jane@example.com',
  avatarUrl: 'https://api.dicebear.com/7.x/avataaars/svg?seed=Jane',
  createdAt: new Date('2024-01-01'),
  updatedAt: new Date('2024-11-01'),
  stripeCustomerId: null,
  githubInstallationId: null,
};

// Action callbacks
const onCreateBlank = fn();
const onImport = fn();
const onSearchChange = fn();

/**
 * Default top bar with logged-in user
 */
export const Default: Story = {
  args: {
    user: mockUser,
    searchQuery: '',
    onSearchChange,
    recentSearches: [],
    isCreatingProject: false,
    onCreateBlank,
    onImport,
    homeRoute: '/',
  },
};

/**
 * Top bar with active search query
 */
export const WithSearch: Story = {
  args: {
    user: mockUser,
    searchQuery: 'dashboard',
    onSearchChange,
    recentSearches: ['dashboard', 'landing', 'admin', 'portfolio'],
    isCreatingProject: false,
    onCreateBlank,
    onImport,
  },
};

/**
 * Top bar while creating a project
 */
export const CreatingProject: Story = {
  args: {
    user: mockUser,
    searchQuery: '',
    onSearchChange,
    recentSearches: [],
    isCreatingProject: true,
```

## Overview

File located at `apps/web/client/src/stories/TopBar.stories.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
