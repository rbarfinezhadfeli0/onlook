# Documentation: lazy-image.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/projects/_components/templates/lazy-image.tsx`
- **Type**: TypeScript
- **Size**: 3355 bytes
- **Lines**: 113

## Source Preview

```tsx
"use client";

import { motion } from "motion/react";
import { useEffect, useRef, useState } from "react";

interface LazyImageProps {
    src: string | null;
    alt: string;
    className?: string;
    placeholderClassName?: string;
    onLoad?: () => void;
    onError?: () => void;
    cardStyle?: boolean;
}

export function LazyImage({
    src,
    alt,
    className = "",
    placeholderClassName = "",
    onLoad,
    onError,
    cardStyle = false
}: LazyImageProps) {
    const [isLoaded, setIsLoaded] = useState(false);
    const [isInView, setIsInView] = useState(false);
    const [hasError, setHasError] = useState(false);
    const imgRef = useRef<HTMLImageElement>(null);
    const containerRef = useRef<HTMLDivElement>(null);

    useEffect(() => {
        const observer = new IntersectionObserver(
            ([entry]) => {
                if (entry?.isIntersecting) {
                    setIsInView(true);
                    observer.disconnect();
                }
            },
            {
                rootMargin: "50px"
            }
        );

        if (containerRef.current) {
            observer.observe(containerRef.current);
        }

        return () => observer.disconnect();
    }, []);

    const handleLoad = () => {
        setIsLoaded(true);
        onLoad?.();
    };

    const handleError = () => {
        setHasError(true);
        onError?.();
    };

    const renderImageContent = () => (
        <>
            <div
                className={`absolute inset-0 bg-secondary ${placeholderClassName}`}
            />

            {!isLoaded && !hasError && (
                <div className="absolute inset-0 bg-gradient-to-r from-transparent via-foreground/10 to-transparent animate-shimmer" />
            )}

            {isInView && !hasError && src && (
                <motion.img
                    ref={imgRef}
                    src={src}
                    alt={alt}
                    className={cardStyle ? "absolute inset-0 w-full h-full object-cover" : `absolute inset-0 w-full h-full object-cover ${className}`}
                    onLoad={handleLoad}
                    onError={handleError}
                    initial={{ opacity: 0 }}
                    animate={{ opacity: isLoaded ? 1 : 0 }}
                    transition={{
                        duration: 0.3,
                        ease: [0.25, 0.46, 0.45, 0.94]
                    }}
                />
            )}

            {(hasError || !src) && (
                <div className="absolute inset-0 bg-secondary flex items-center justify-center">
                    <div className="text-foreground-tertiary text-lg">
                        {hasError ? 'Failed to load' : 'No image available'}
                    </div>
                </div>
            )}
        </>
    );

    return (
        <div
            ref={containerRef}
```

## Overview

File located at `apps/web/client/src/app/projects/_components/templates/lazy-image.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
