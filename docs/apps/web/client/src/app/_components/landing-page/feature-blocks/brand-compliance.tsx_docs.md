# Documentation: brand-compliance.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/landing-page/feature-blocks/brand-compliance.tsx`
- **Type**: TypeScript
- **Size**: 9040 bytes
- **Lines**: 144

## Source Preview

```tsx
import { Icons } from '@onlook/ui/icons';
import { ColorSwatchGroup } from '../color-swatch-group';
import React, { useRef, useState, useCallback, useEffect } from 'react';

function ParallaxContainer({ children, speed = 0.1 }: { children: React.ReactNode, speed?: number }) {
    const containerRef = useRef<HTMLDivElement>(null);
    const [transform, setTransform] = useState(0);
    const ticking = useRef(false);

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

export function BrandComplianceBlock() {
    return (
        <div className="flex flex-col gap-4">
            <div className="w-full h-100 bg-background-onlook/80 rounded-lg mb-6 relative overflow-hidden">
                <ParallaxContainer speed={0.04}>
                    <div className="w-60 h-100 rounded-xl overflow-hidden absolute left-1/14 top-7 flex flex-col items-center justify-start bg-black/85 backdrop-blur-2xl border-[0.5px] border-foreground-primary/20">
                        <p className="text-foreground-primary text-regular font-light w-full text-left px-3 py-2 border-b-[0.5px] border-foreground-primary/20">Brand Colors</p>
                        <div className="w-full h-full overflow-y-auto px-3 py-2 flex flex-col gap-2">
                            <ColorSwatchGroup label="Slate" colorClasses={[
                                "bg-slate-50","bg-slate-100","bg-slate-200","bg-slate-300","bg-slate-400","bg-slate-500",
                                "bg-slate-500","bg-slate-600","bg-slate-700","bg-slate-800","bg-slate-900","bg-slate-900"
                            ]} />
                            <ColorSwatchGroup label="Gray" colorClasses={[
                                "bg-gray-50","bg-gray-100","bg-gray-200","bg-gray-300","bg-gray-400","bg-gray-500",
                                "bg-gray-500","bg-gray-600","bg-gray-700","bg-gray-800","bg-gray-900","bg-gray-900"
                            ]} />
                            <ColorSwatchGroup label="Zinc" colorClasses={[
                                "bg-zinc-50","bg-zinc-100","bg-zinc-200","bg-zinc-300","bg-zinc-400","bg-zinc-500",
                                "bg-zinc-500","bg-zinc-600","bg-zinc-700","bg-zinc-800","bg-zinc-900","bg-zinc-900"
                            ]} />
                            <ColorSwatchGroup label="Orange" colorClasses={[
                                "bg-orange-50","bg-orange-100","bg-orange-200","bg-orange-300","bg-orange-400","bg-orange-500",
                                "bg-orange-500","bg-orange-600","bg-orange-700","bg-orange-800","bg-orange-900","bg-orange-900"
                            ]} />
                            <ColorSwatchGroup label="Amber" colorClasses={[
                                "bg-amber-50","bg-amber-100","bg-amber-200","bg-amber-300","bg-amber-400","bg-amber-500",
                                "bg-amber-500","bg-amber-600","bg-amber-700","bg-amber-800","bg-amber-900","bg-amber-900"
                            ]} />

                            <ColorSwatchGroup label="Lime" colorClasses={[
                                "bg-lime-50","bg-lime-100","bg-lime-200","bg-lime-300","bg-lime-400","bg-lime-500",
                                "bg-lime-500","bg-lime-600","bg-lime-700","bg-lime-800","bg-lime-900","bg-lime-900"
                            ]} />
                            <ColorSwatchGroup label="Green" colorClasses={[
                                "bg-green-50","bg-green-100","bg-green-200","bg-green-300","bg-green-400","bg-green-500",
                                "bg-green-500","bg-green-600","bg-green-700","bg-green-800","bg-green-900","bg-green-900"
                            ]} />
                        </div>
                    </div>
                </ParallaxContainer>
                <ParallaxContainer speed={-0.04}>
                    <div className="w-60 h-100 rounded-xl overflow-hidden absolute right-1/14 top-20 flex flex-col items-center justify-start bg-black/50 backdrop-blur-2xl border-[0.5px] border-foreground-primary/20">
                        <p className="text-foreground-primary text-regular font-light w-full text-left px-3 py-2 border-b-[0.5px] border-foreground-primary/20">Brand Colors</p>
```

## Overview

File located at `apps/web/client/src/app/_components/landing-page/feature-blocks/brand-compliance.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
