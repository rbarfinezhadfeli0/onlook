# Documentation: Button.stories.tsx

## File Metadata
- **Path**: `apps/web/client/src/stories/Button.stories.tsx`
- **Type**: TypeScript
- **Size**: 2295 bytes
- **Lines**: 88

## Source Preview

```tsx
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from '@onlook/ui/button';
import { Heart, Plus, Trash2 } from 'lucide-react';

const meta = {
    title: 'UI/Button',
    component: Button,
    parameters: {
        layout: 'centered',
    },
    tags: ['autodocs'],
    argTypes: {
        variant: {
            control: 'select',
            options: ['default', 'destructive', 'outline', 'secondary', 'ghost', 'link'],
        },
        size: {
            control: 'select',
            options: ['default', 'sm', 'lg', 'icon', 'toolbar'],
        },
        asChild: {
            control: 'boolean',
        },
    },
} satisfies Meta<typeof Button>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Default: Story = {
    args: {
        children: 'Button',
        variant: 'default',
        size: 'default',
    },
};

export const Destructive: Story = {
    args: {
        children: 'Delete',
        variant: 'destructive',
    },
};

export const Outline: Story = {
    args: {
        children: 'Outline',
        variant: 'outline',
    },
};

export const WithIcon: Story = {
    args: {
        children: (
            <>
                <Plus />
                Add Item
            </>
        ),
        variant: 'default',
    },
};

export const AllVariants: Story = {
    render: () => (
        <div className="flex flex-col gap-4">
            <div className="flex gap-2 items-center">
                <Button variant="default">Default</Button>
                <Button variant="destructive">Destructive</Button>
                <Button variant="outline">Outline</Button>
                <Button variant="secondary">Secondary</Button>
                <Button variant="ghost">Ghost</Button>
                <Button variant="link">Link</Button>
            </div>
            <div className="flex gap-2 items-center">
                <Button size="sm">Small</Button>
                <Button size="default">Default</Button>
                <Button size="lg">Large</Button>
                <Button size="icon">
                    <Heart />
                </Button>
                <Button size="toolbar" variant="ghost">
                    <Trash2 />
                </Button>
            </div>
        </div>
    ),
};
```

## Overview

File located at `apps/web/client/src/stories/Button.stories.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
