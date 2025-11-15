# Documentation: setup.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/import/github/_components/setup.tsx`
- **Type**: TypeScript
- **Size**: 17560 bytes
- **Lines**: 304

## Source Preview

```tsx
import { Button } from '@onlook/ui/button';
import { Card, CardContent, CardDescription, CardTitle } from '@onlook/ui/card';
import { Icons } from '@onlook/ui/icons';
import { Input } from '@onlook/ui/input';
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@onlook/ui/select';
import { motion } from 'motion/react';
import { useCallback, useEffect, useRef, useState } from 'react';
import { StepContent, StepFooter, StepHeader } from '../../steps';
import { useImportGithubProject } from '../_context';

export const SetupGithub = () => {
    const {
        prevStep,
        selectedOrg,
        setSelectedOrg,
        nextStep,
        selectedRepo,
        setSelectedRepo,
        githubData,
        repositoryImport,
        installation,
    } = useImportGithubProject();

    const [searchQuery, setSearchQuery] = useState('');
    const [isSearchExpanded, setIsSearchExpanded] = useState(false);
    const [canScrollUp, setCanScrollUp] = useState(false);
    const [canScrollDown, setCanScrollDown] = useState(false);
    const searchInputRef = useRef<HTMLInputElement>(null);
    const searchContainerRef = useRef<HTMLDivElement>(null);
    const scrollContainerRef = useRef<HTMLDivElement>(null);

    const handleOrganizationSelect = (value: string) => {
        if (value === 'all') {
            setSelectedOrg(null);
        } else {
            const organization = githubData.organizations.find((org: any) => org.login === value);
            setSelectedOrg(organization || null);
        }
        setSelectedRepo(null);
    };

    const handleRepositorySelect = (value: string) => {
        const repository = githubData.repositories.find((repo: any) => repo.full_name === value);
        setSelectedRepo(repository || null);
    };

    // Handle search toggle
    const handleSearchToggle = () => {
        if (isSearchExpanded) {
            setSearchQuery('');
            setIsSearchExpanded(false);
        } else {
            setIsSearchExpanded(true);
            setTimeout(() => searchInputRef.current?.focus(), 100);
        }
    };

    // Filter repositories by organization and search query
    const filteredRepositories = githubData.repositories.filter((repo: any) => {
        const matchesOrg = selectedOrg ? repo.owner.login === selectedOrg.login : true;
        const matchesSearch = searchQuery.trim() === '' ||
            repo.name.toLowerCase().includes(searchQuery.toLowerCase()) ||
            repo.full_name.toLowerCase().includes(searchQuery.toLowerCase()) ||
            (repo.description && repo.description.toLowerCase().includes(searchQuery.toLowerCase()));
        return matchesOrg && matchesSearch;
    });

    const updateScrollIndicators = useCallback(() => {
        const container = scrollContainerRef.current;
        if (!container) return;

        const { scrollTop, scrollHeight, clientHeight } = container;
        setCanScrollUp(scrollTop > 0);
        setCanScrollDown(scrollTop + clientHeight < scrollHeight);
    }, []);

    useEffect(() => {
        updateScrollIndicators();
    }, [filteredRepositories, updateScrollIndicators]);

    // Handle click outside to close search
    useEffect(() => {
        const handleClickOutside = (event: MouseEvent) => {
            if (
                searchContainerRef.current &&
                !searchContainerRef.current.contains(event.target as Node)
            ) {
                if (searchQuery === '') {
                    setIsSearchExpanded(false);
                }
            }
        };
        document.addEventListener('mousedown', handleClickOutside);
        return () => document.removeEventListener('mousedown', handleClickOutside);
    }, [searchQuery]);

    return (
        <>
            <StepHeader>
                <CardTitle>{'Setup your project'}</CardTitle>
```

## Overview

File located at `apps/web/client/src/app/projects/import/github/_components/setup.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
