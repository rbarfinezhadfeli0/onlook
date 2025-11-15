# Documentation: page.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/about/page.tsx`
- **Type**: TypeScript
- **Size**: 43649 bytes
- **Lines**: 621

## Source Preview

```tsx
"use client";
import { WebsiteLayout } from '@/app/_components/website-layout';
import { useReducedMotion } from '@onlook/ui/hooks';
import { Icons } from '@onlook/ui/icons';
import { motion } from 'motion/react';
import { useEffect, useLayoutEffect, useRef, useState } from 'react';
import { useParallaxCursor } from '../../hooks/use-parallax-cursor';
import { ButtonLink } from '../_components/button-link';
import { CTASection } from '../_components/landing-page/cta-section';
import { Illustrations } from '../_components/landing-page/illustrations';
import { useGitHubStats } from '../_components/top-bar/github';
import { vujahdayScript } from '../fonts';

export default function AboutPage() {
    const { raw: starCount, contributors } = useGitHubStats();
    const parallax = useParallaxCursor({ intensity: 0.15, smoothness: 0.08 });
    const prefersReducedMotion = useReducedMotion();

    // Responsive state for mobile detection
    const [isMobile, setIsMobile] = useState(false);

    useEffect(() => {
        const checkMobile = () => {
            setIsMobile(window.innerWidth < 768); // md breakpoint
        };

        checkMobile();
        window.addEventListener('resize', checkMobile);
        return () => window.removeEventListener('resize', checkMobile);
    }, []);

    // Timeline line dynamic positioning
    const timelineContainerRef = useRef<HTMLDivElement>(null);
    const firstSquareRef = useRef<HTMLDivElement>(null);
    const lastSquareRef = useRef<HTMLDivElement>(null);
    const [lineStyle, setLineStyle] = useState<{ top: number; height: number }>({ top: 0, height: 0 });

    useLayoutEffect(() => {
        function updateLine() {
            if (!timelineContainerRef.current || !firstSquareRef.current || !lastSquareRef.current) return;
            const containerRect = timelineContainerRef.current.getBoundingClientRect();
            const firstRect = firstSquareRef.current.getBoundingClientRect();
            const lastRect = lastSquareRef.current.getBoundingClientRect();
            const top = firstRect.top + firstRect.height / 2 - containerRect.top;
            const bottom = lastRect.top + lastRect.height / 2 - containerRect.top;
            setLineStyle({ top, height: bottom - top });
        }
        updateLine();
        window.addEventListener('resize', updateLine);
        return () => window.removeEventListener('resize', updateLine);
    }, []);

    // Helper function to conditionally apply blur animations based on reduced motion preference
    const getBlurAnimationProps = (delay: number = 0, includeStyle: boolean = true, customViewport?: any) => {
        const baseProps = {
            initial: prefersReducedMotion ? { opacity: 0 } : { opacity: 0, filter: "blur(4px)" },
            whileInView: prefersReducedMotion ? { opacity: 1 } : { opacity: 1, filter: "blur(0px)" },
            viewport: customViewport || { once: true, margin: "-100px 0px -100px 0px", amount: 0.3 },
            transition: {
                duration: prefersReducedMotion ? 0.3 : 0.6,
                delay,
                ease: [0.25, 0.46, 0.45, 0.94] as const
            }
        };

        if (includeStyle) {
            return {
                ...baseProps,
                style: {
                    willChange: prefersReducedMotion ? "opacity" : "opacity, filter",
                    transform: "translateZ(0)"
                }
            };
        }

        return baseProps;
    };

    return (
        <WebsiteLayout showFooter={true}>
            <main className="bg-background text-foreground-primary">
                {/* Hero Section */}
                <section className="py-64 bg-black text-foreground-primary">
                    <div className="max-w-6xl mx-auto px-8">
                        <motion.h1
                            className="text-6xl font-light leading-tight mb-24 text-left"
                            {...getBlurAnimationProps()}
                        >
                            Design deserves<br />better tools
                        </motion.h1>

                        {/* Stats - shown below title on mobile/midsize, hidden on large screens */}
                        <motion.div
                            className="block lg:hidden mb-24"
                            {...getBlurAnimationProps(0.1)}
                        >
                            <div className="grid grid-cols-1 md:grid-cols-2 grid-rows-2 gap-y-6 gap-x-6 w-full">
                                {/* Stat 1 */}
                                <div className="row-start-1 col-start-1 text-left">
                                    <div className="text-3xl font-light mb-1">{starCount !== null ? starCount.toLocaleString() : ''}</div>
```

## Overview

File located at `apps/web/client/src/app/about/page.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
