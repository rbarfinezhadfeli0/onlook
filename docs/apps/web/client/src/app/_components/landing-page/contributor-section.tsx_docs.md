# Documentation: contributor-section.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/landing-page/contributor-section.tsx`
- **Type**: TypeScript
- **Size**: 8998 bytes
- **Lines**: 205

## Source Preview

```tsx
'use client';

import './contributor.css';

import { Icons } from '@onlook/ui/icons';
import Link from 'next/link';
import { useEffect, useState } from 'react';

interface Contributor {
    login: string;
    avatar_url: string;
    id: number;
}

// Floating Circles: two concentric rings
const FloatingRings = () => {
    const [isMd, setIsMd] = useState(false);
    const [contributors, setContributors] = useState<Contributor[]>([]);
    const [isLoading, setIsLoading] = useState(true);
    const [mounted, setMounted] = useState(false);

    useEffect(() => {
        setMounted(true);
        const media = window.matchMedia('(min-width: 768px)');
        const listener = () => setIsMd(media.matches);
        media.addEventListener('change', listener);
        setIsMd(media.matches);
        return () => media.removeEventListener('change', listener);
    }, []);

    useEffect(() => {
        const fetchContributors = async () => {
            try {
                const response = await fetch('https://api.github.com/repos/onlook-dev/onlook/contributors?per_page=100');
                if (!response.ok) {
                    throw new Error('Failed to fetch contributors');
                }
                const data = await response.json();
                const filteredContributors = data.filter((contributor: Contributor) => {
                    return contributor.avatar_url && !contributor.login.includes('[bot]');
                });
                setContributors(filteredContributors);
            } catch (error) {
                console.error('Failed to fetch contributors:', error);
            } finally {
                setIsLoading(false);
            }
        };

        fetchContributors();
    }, []);

    if (!mounted) {
        return null;
    }

    // Tighter radii for mobile
    const innerRadius = isMd ? 260 * 1.4 : 260;
    const outerRadius = isMd ? 340 * 1.4 : 380;
    const size = 840;
    const center = size / 2;

    // Number of faces in each ring
    const innerRingCount = isMd ? 24 : Math.floor(24 * 0.6);
    const outerRingCount = isMd ? 30 : Math.floor(30 * 0.6);

    return (
        <div
            className="absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 aspect-square pointer-events-none"
            style={{ width: size, height: size }}
        >
            {/* Inner ring (clockwise) */}
            <div className="absolute left-1/2 top-1/2 w-full h-full spin-normal">
                {Array.from({ length: innerRingCount }).map((_, i) => {
                    const angle = (i / innerRingCount) * 2 * Math.PI;
                    const x = center + Math.cos(angle) * innerRadius;
                    const y = center + Math.sin(angle) * innerRadius;
                    const contributor = !isLoading && contributors.length > 0 ? contributors[i % contributors.length] : null;
                    return (
                        <div
                            key={`inner-${i}`}
                            className="absolute rounded-full bg-white/20 border border-foreground-primary/40 border-[0.5px] shadow-lg overflow-hidden counter-spin"
                            style={{
                                width: '56px',
                                height: '56px',
                                left: `${x - 28}px`,
                                top: `${y - 28}px`,
                                transformOrigin: 'center center'
                            }}
                        >
                            {contributor && (
                                <img
                                    src={contributor.avatar_url}
                                    alt={`${contributor.login}'s avatar`}
                                    className="w-full h-full object-cover"
                                    loading="lazy"
                                />
                            )}
                        </div>
                    );
```

## Overview

File located at `apps/web/client/src/app/_components/landing-page/contributor-section.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
