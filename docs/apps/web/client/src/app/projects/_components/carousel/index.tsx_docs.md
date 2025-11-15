# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/_components/carousel/index.tsx`
- **Type**: TypeScript
- **Size**: 5896 bytes
- **Lines**: 158

## Source Preview

```tsx
'use client';

import { Icons } from '@onlook/ui/icons';
import { cn } from '@onlook/ui/utils';
import { AnimatePresence, motion } from 'motion/react';
import { useEffect, useRef, useState, type ReactNode } from 'react';

interface CarouselProps {
    children: ReactNode;
    gap?: string;
    className?: string;
    scrollAmount?: number;
    tolerance?: number;
}

const SCROLL_AMOUNT = 300;
const SCROLL_TOLERANCE = 10;

export function Carousel({
    children,
    gap = 'gap-4',
    className,
    scrollAmount = SCROLL_AMOUNT,
    tolerance = SCROLL_TOLERANCE,
}: CarouselProps) {
    const scrollRef = useRef<HTMLDivElement>(null);
    const [showLeftButton, setShowLeftButton] = useState(false);
    const [showRightButton, setShowRightButton] = useState(false);

    // Check overflow and handle scroll position
    useEffect(() => {
        const checkOverflow = () => {
            if (scrollRef.current) {
                const { scrollLeft, scrollWidth, clientWidth } = scrollRef.current;
                const hasOverflow = scrollWidth > clientWidth;
                const isAtEnd = scrollLeft + clientWidth >= scrollWidth - tolerance;

                setShowLeftButton(scrollLeft > tolerance);
                setShowRightButton(hasOverflow && !isAtEnd);
            }
        };

        const handleScroll = () => {
            if (scrollRef.current) {
                const { scrollLeft, scrollWidth, clientWidth } = scrollRef.current;

                setShowLeftButton(scrollLeft > tolerance);

                const isAtEnd = scrollLeft + clientWidth >= scrollWidth - tolerance;
                setShowRightButton(!isAtEnd && scrollWidth > clientWidth);
            }
        };

        const scrollContainer = scrollRef.current;
        if (scrollContainer) {
            scrollContainer.addEventListener('scroll', handleScroll);
            window.addEventListener('resize', checkOverflow);

            // Initial check
            checkOverflow();

            return () => {
                scrollContainer.removeEventListener('scroll', handleScroll);
                window.removeEventListener('resize', checkOverflow);
            };
        }
    }, [tolerance, children]);

    const scrollLeft = () => {
        if (scrollRef.current) {
            scrollRef.current.scrollBy({
                left: -scrollAmount,
                behavior: 'smooth',
            });
        }
    };

    const scrollRight = () => {
        if (scrollRef.current) {
            scrollRef.current.scrollBy({
                left: scrollAmount,
                behavior: 'smooth',
            });
        }
    };

    return (
        <div className="relative overflow-x-visible">
            {/* Left gradient - only visible when scrolled */}
            <AnimatePresence>
                {showLeftButton && (
                    <motion.div
                        initial={{ opacity: 0 }}
                        animate={{ opacity: 1 }}
                        exit={{ opacity: 0 }}
                        className="absolute left-0 top-0 bottom-0 w-16 bg-gradient-to-r from-background to-transparent pointer-events-none z-10"
                    />
                )}
            </AnimatePresence>
```

## Overview

File located at `apps/web/client/src/app/projects/_components/carousel/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
