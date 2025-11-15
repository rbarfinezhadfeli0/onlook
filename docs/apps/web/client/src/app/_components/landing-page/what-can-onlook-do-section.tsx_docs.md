# Documentation: what-can-onlook-do-section.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/landing-page/what-can-onlook-do-section.tsx`
- **Type**: TypeScript
- **Size**: 14958 bytes
- **Lines**: 342

## Source Preview

```tsx
import React, { useCallback, useEffect, useRef, useState } from 'react';
import { vujahdayScript } from '@/app/fonts';
import { AiChatPreviewBlock } from './feature-blocks/ai-chat-preview-block';
import { BrandComplianceBlock } from './feature-blocks/brand-compliance';
import { ComponentsBlock } from './feature-blocks/components';
import { DirectEditingBlock } from './feature-blocks/direct-editing';
import { LayersBlock } from './feature-blocks/layers';
import { RevisionHistory } from './feature-blocks/revision-history';

// Hook to detect operating system
function useOperatingSystem() {
    const [os, setOs] = useState<'mac' | 'windows' | 'linux' | 'unknown'>('unknown');

    useEffect(() => {
        const userAgent = navigator.userAgent.toLowerCase();

        if (userAgent.includes('mac')) {
            setOs('mac');
        } else if (userAgent.includes('win')) {
            setOs('windows');
        } else if (userAgent.includes('linux')) {
            setOs('linux');
        } else {
            setOs('unknown');
        }
    }, []);

    return os;
}

function VersionRow({ title, subtitle, children, selected, onClick }: { title: string, subtitle: string, children?: React.ReactNode, selected?: boolean, onClick?: () => void }) {
    return (
        <div
            className={`flex flex-row items-center justify-between px-4 py-3 cursor-pointer transition-colors ${selected ? 'bg-background-onlook/90' : 'bg-transparent'} hover:bg-background-onlook/90`}
            onClick={onClick}
        >
            <div>
                <div className="text-foreground-primary text-mini font-medium mb-1">{title}</div>
                <div className="text-foreground-tertiary text-mini font-light">{subtitle}</div>
            </div>
            {children && <div className="flex flex-row gap-1">{children}</div>}
        </div>
    );
}

function ParallaxContainer({ children, speed = 0.1 }: { children: React.ReactNode, speed?: number }) {
    const containerRef = useRef<HTMLDivElement>(null);
    const [transform, setTransform] = useState(0);
    const ticking = useRef(false);
    const lastScrollY = useRef(0);

    const updateTransform = useCallback(() => {
        if (!containerRef.current) return;

        const rect = containerRef.current.getBoundingClientRect();
        const viewportHeight = window.innerHeight;

        // Calculate how far the element is from the center of the viewport
        const distanceFromCenter = rect.top + rect.height / 2 - viewportHeight / 2;

        // Apply transform based on distance from center
        setTransform(distanceFromCenter * speed);

        ticking.current = false;
    }, [speed]);

    useEffect(() => {
        const handleScroll = () => {
            if (!ticking.current) {
                window.requestAnimationFrame(() => {
                    updateTransform();
                });
                ticking.current = true;
            }
        };

        // Use passive scroll listener for better performance
        window.addEventListener('scroll', handleScroll, { passive: true });
        updateTransform(); // Initial calculation

        return () => window.removeEventListener('scroll', handleScroll);
    }, [updateTransform]);

    return (
        <div
            ref={containerRef}
            style={{
                transform: `translate3d(0, ${transform}px, 0)`,
                transition: 'transform 0.1s cubic-bezier(0.4, 0, 0.2, 1)',
                willChange: 'transform',
                backfaceVisibility: 'hidden',
                perspective: '1000px'
            }}
        >
            {children}
        </div>
    );
}

export function WhatCanOnlookDoSection() {
```

## Overview

File located at `apps/web/client/src/app/_components/landing-page/what-can-onlook-do-section.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
