# Documentation: top-bar-presentation.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/_components/top-bar-presentation.tsx`
- **Type**: TypeScript
- **Size**: 8532 bytes
- **Lines**: 191

## Source Preview

```tsx
'use client';

import { transKeys } from '@/i18n/keys';
import type { User } from '@onlook/models';
import { Avatar, AvatarFallback, AvatarImage } from '@onlook/ui/avatar';
import { Button } from '@onlook/ui/button';
import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuItem,
    DropdownMenuTrigger,
} from '@onlook/ui/dropdown-menu';
import { Icons } from '@onlook/ui/icons';
import { Input } from '@onlook/ui/input';
import { cn } from '@onlook/ui/utils';
import { getInitials } from '@onlook/utility';
import { motion } from 'motion/react';
import { useTranslations } from 'next-intl';
import Link from 'next/link';
import { useEffect, useRef, useState } from 'react';

interface TopBarPresentationProps {
    /** Current user data */
    user?: User | null;
    /** Current search query */
    searchQuery?: string;
    /** Callback when search changes */
    onSearchChange?: (q: string) => void;
    /** Recent search suggestions */
    recentSearches?: string[];
    /** Whether a project is being created */
    isCreatingProject?: boolean;
    /** Callback when creating a blank project */
    onCreateBlank?: () => void;
    /** Callback when importing a project */
    onImport?: () => void;
    /** Home route path */
    homeRoute?: string;
}

/**
 * TopBarPresentation - Pure presentational version of the TopBar component.
 * Receives all data and callbacks as props instead of using hooks/context.
 */
export const TopBarPresentation = ({
    user,
    searchQuery,
    onSearchChange,
    recentSearches = [],
    isCreatingProject = false,
    onCreateBlank,
    onImport,
    homeRoute = '/',
}: TopBarPresentationProps) => {
    const t = useTranslations();
    const [isSearchFocused, setIsSearchFocused] = useState(false);
    const searchInputRef = useRef<HTMLInputElement>(null);
    const searchContainerRef = useRef<HTMLDivElement>(null);

    useEffect(() => {
        const handleClickOutside = (event: MouseEvent) => {
            if (
                searchContainerRef.current &&
                !searchContainerRef.current.contains(event.target as Node)
            ) {
                setIsSearchFocused(false);
            }
        };
        document.addEventListener('mousedown', handleClickOutside);
        return () => document.removeEventListener('mousedown', handleClickOutside);
    }, []);

    useEffect(() => {
        const handleEscape = (e: KeyboardEvent) => {
            if (e.key === 'Escape') {
                setIsSearchFocused(false);
                searchInputRef.current?.blur();
                onSearchChange?.('');
            }
        };

        document.addEventListener('keydown', handleEscape);
        return () => {
            document.removeEventListener('keydown', handleEscape);
        };
    }, [onSearchChange]);

    return (
        <div className="w-full max-w-6xl mx-auto flex items-center justify-between p-4 text-small text-foreground-secondary gap-6">
            <Link href={homeRoute} className="flex items-center justify-start mt-0 py-3">
                <Icons.OnlookTextLogo className="w-24" viewBox="0 0 139 17" />
            </Link>

            {typeof onSearchChange === 'function' ? (
                <div className="flex-1 flex justify-center min-w-0">
                    <motion.div
                        ref={searchContainerRef}
                        className="relative w-full hidden sm:block"
                        initial={false}
                        animate={isSearchFocused ?
```

## Overview

File located at `apps/web/client/src/app/projects/_components/top-bar-presentation.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
