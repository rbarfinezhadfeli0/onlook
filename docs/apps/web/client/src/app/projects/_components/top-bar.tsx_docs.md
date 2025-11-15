# Documentation: top-bar.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/_components/top-bar.tsx`
- **Type**: TypeScript
- **Size**: 11600 bytes
- **Lines**: 267

## Source Preview

```tsx
'use client';

import { useAuthContext } from '@/app/auth/auth-context';
import { CurrentUserAvatar } from '@/components/ui/avatar-dropdown';
import { transKeys } from '@/i18n/keys';
import { api } from '@/trpc/react';
import { LocalForageKeys, Routes } from '@/utils/constants';
import { SandboxTemplates, Templates } from '@onlook/constants';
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
import localforage from 'localforage';
import { motion } from 'motion/react';
import { useTranslations } from 'next-intl';
import Link from 'next/link';
import { useRouter } from 'next/navigation';
import { useEffect, useRef, useState } from 'react';
import { toast } from 'sonner';

const RECENT_SEARCHES_KEY = 'onlook_recent_searches';
const RECENT_COLORS_KEY = 'onlook_recent_colors';

interface TopBarProps {
    searchQuery?: string;
    onSearchChange?: (q: string) => void;
}

export const TopBar = ({ searchQuery, onSearchChange }: TopBarProps) => {
    const t = useTranslations();
    const router = useRouter();
    const [isSearchFocused, setIsSearchFocused] = useState(false);
    const [recentSearches, setRecentSearches] = useState<string[]>([]);
    const [recentColors, setRecentColors] = useState<string[]>([]);
    const [isCreatingProject, setIsCreatingProject] = useState(false);
    const searchInputRef = useRef<HTMLInputElement>(null);
    const searchContainerRef = useRef<HTMLDivElement>(null);

    // API hooks
    const { data: user } = api.user.get.useQuery();
    const { mutateAsync: forkSandbox } = api.sandbox.fork.useMutation();
    const { mutateAsync: createProject } = api.project.create.useMutation();
    const { setIsAuthModalOpen } = useAuthContext();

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

    // Load suggestions from localforage
    useEffect(() => {
        const loadRecentSearches = async () => {
            try {
                const rs = await localforage.getItem<string[]>(RECENT_SEARCHES_KEY) ?? []
                if (Array.isArray(rs)) setRecentSearches(rs.slice(0, 6));
            } catch { }
        };
        loadRecentSearches();
        const loadRecentColors = async () => {
            try {
                const rc = await localforage.getItem<string[]>(RECENT_COLORS_KEY) ?? []
                if (Array.isArray(rc)) setRecentColors(rc.slice(0, 10));
            } catch { }
        };
        loadRecentColors();
    }, []);

    // Persist non-empty search queries to recent
    useEffect(() => {
        const q = (searchQuery ?? '').trim();
        if (!q) return;
        const timer = setTimeout(async () => {
            try {
                const recentSearches = (await localforage.getItem<string[]>(RECENT_SEARCHES_KEY)) ?? []
                const rs = new Set<string>([
                    q,
                    ...recentSearches,
                ]);
                const arr = Array.from(rs).slice(0, 8);
                localforage.setItem(RECENT_SEARCHES_KEY, arr);
                setRecentSearches(arr);
            } catch { }
        }, 600);
        return () => clearTimeout(timer);
    }, [searchQuery]);
```

## Overview

File located at `apps/web/client/src/app/projects/_components/top-bar.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
