# Documentation: web-preview.tsx

## File Metadata
- **Path**: `packages/ui/src/components/ai-elements/web-preview.tsx`
- **Type**: TypeScript
- **Size**: 7309 bytes
- **Lines**: 227

## Source Preview

```tsx
'use client';

import { ChevronDownIcon } from 'lucide-react';
import type { ComponentProps, ReactNode } from 'react';
import { createContext, useContext, useState } from 'react';
import { Button } from '../../components/button';
import { Collapsible, CollapsibleContent, CollapsibleTrigger } from '../../components/collapsible';
import { Input } from '../../components/input';
import { Tooltip, TooltipContent, TooltipProvider, TooltipTrigger } from '../../components/tooltip';
import { cn } from '../../utils/index';

export type WebPreviewContextValue = {
    url: string;
    setUrl: (url: string) => void;
    consoleOpen: boolean;
    setConsoleOpen: (open: boolean) => void;
};

const WebPreviewContext = createContext<WebPreviewContextValue | null>(null);

const useWebPreview = () => {
    const context = useContext(WebPreviewContext);
    if (!context) {
        throw new Error('WebPreview components must be used within a WebPreview');
    }
    return context;
};

export type WebPreviewProps = ComponentProps<'div'> & {
    defaultUrl?: string;
    onUrlChange?: (url: string) => void;
};

export const WebPreview = ({
    className,
    children,
    defaultUrl = '',
    onUrlChange,
    ...props
}: WebPreviewProps) => {
    const [url, setUrl] = useState(defaultUrl);
    const [consoleOpen, setConsoleOpen] = useState(false);

    const handleUrlChange = (newUrl: string) => {
        setUrl(newUrl);
        onUrlChange?.(newUrl);
    };

    const contextValue: WebPreviewContextValue = {
        url,
        setUrl: handleUrlChange,
        consoleOpen,
        setConsoleOpen,
    };

    return (
        <WebPreviewContext.Provider value={contextValue}>
            <div
                className={cn('flex size-full flex-col rounded-lg border bg-card', className)}
                {...props}
            >
                {children}
            </div>
        </WebPreviewContext.Provider>
    );
};

export type WebPreviewNavigationProps = ComponentProps<'div'>;

export const WebPreviewNavigation = ({
    className,
    children,
    ...props
}: WebPreviewNavigationProps) => (
    <div className={cn('flex items-center gap-1 border-b p-2', className)} {...props}>
        {children}
    </div>
);

export type WebPreviewNavigationButtonProps = ComponentProps<typeof Button> & {
    tooltip?: string;
};

export const WebPreviewNavigationButton = ({
    onClick,
    disabled,
    tooltip,
    children,
    ...props
}: WebPreviewNavigationButtonProps) => (
    <TooltipProvider>
        <Tooltip>
            <TooltipTrigger asChild>
                <Button
                    className="h-8 w-8 p-0 hover:text-foreground"
                    disabled={disabled}
                    onClick={onClick}
                    size="sm"
                    variant="ghost"
                    {...props}
```

## Overview

File located at `packages/ui/src/components/ai-elements/web-preview.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
