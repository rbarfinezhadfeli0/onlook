# Documentation: responsive-website.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/landing-page/feature-blocks/responsive-website.tsx`
- **Type**: TypeScript
- **Size**: 7801 bytes
- **Lines**: 148

## Source Preview

```tsx
import { Laptop, Menu } from 'lucide-react';
import React, { useEffect, useRef, useState } from 'react';

export function ResponsiveWebsiteBlock() {
    const [websiteWidth, setWebsiteWidth] = useState(400); // Initial width in pixels
    const [isDragging, setIsDragging] = useState(false);
    const [dragStartX, setDragStartX] = useState(0);
    const [dragStartWidth, setDragStartWidth] = useState(0);
    const [dragHandle, setDragHandle] = useState<'left' | 'right' | null>(null);
    const containerRef = useRef<HTMLDivElement>(null);

    const isMobileWidth = websiteWidth < 340;

    const handleMouseDown = (e: React.MouseEvent, handle: 'left' | 'right') => {
        e.preventDefault();
        e.stopPropagation();
        setIsDragging(true);
        setDragHandle(handle);
        setDragStartX(e.clientX);
        setDragStartWidth(websiteWidth);
        document.body.style.cursor = 'ew-resize';
        document.body.style.userSelect = 'none';
    };

    const handleMouseMove = (e: MouseEvent) => {
        if (!isDragging || !dragHandle) return;

        requestAnimationFrame(() => {
            const deltaX = e.clientX - dragStartX;
            let newWidth = dragStartWidth;

            if (dragHandle === 'left') {
                newWidth = Math.max(200, Math.min(600, dragStartWidth - deltaX));
            } else {
                newWidth = Math.max(200, Math.min(600, dragStartWidth + deltaX));
            }

            setWebsiteWidth(newWidth);
        });
    };

    const handleMouseUp = () => {
        if (isDragging) {
            setIsDragging(false);
            setDragHandle(null);
            document.body.style.cursor = '';
            document.body.style.userSelect = '';
        }
    };

    useEffect(() => {
        document.addEventListener('mousemove', handleMouseMove);
        document.addEventListener('mouseup', handleMouseUp);

        return () => {
            document.removeEventListener('mousemove', handleMouseMove);
            document.removeEventListener('mouseup', handleMouseUp);
        };
    }, [isDragging, dragStartX, dragStartWidth, dragHandle]);

    return (
        <div className="flex flex-col gap-4">
            <div className="w-full h-100 bg-[#2E2C2D] rounded-lg mb-6 relative overflow-hidden" ref={containerRef}>
                {/* Mini Website Container */}
                <div
                    className="h-80 bg-[#E5E3DE] rounded-lg border border-[#D1CFC9] shadow-lg absolute left-1/2 top-12 transform -translate-x-1/2"
                    style={{ width: `${websiteWidth}px` }}
                >
                    {/* Browser Header */}
                    <div className="w-full h-8 bg-[#E5E3DE] rounded-t-lg flex items-center justify-between px-3 select-none border-b border-[#D1CFC9]">
                        <div className="flex items-center gap-2">
                            <h2 className="font-serif text-xs text-[#3C342F] uppercase">Ceramix</h2>
                        </div>
                        <div className="flex items-center gap-4 text-[#3C342F] text-[10px]">
                            {isMobileWidth ? (
                                <Menu className="w-5 h-5 text-[#3C342F]" />
                            ) : (
                                <>
                                    <span className="cursor-pointer hover:opacity-70">Shop</span>
                                    <span className="cursor-pointer hover:opacity-70">Contact</span>
                                    <span className="cursor-pointer hover:opacity-70">About</span>
                                </>
                            )}
                        </div>
                    </div>

                    {/* Website Content */}
                    <div className="w-full h-full bg-[#E5E3DE] overflow-hidden select-none flex flex-col items-center justify-start p-4 pt-8">
                        {/* Hero Content */}
                        <div className="text-center text-[#3C342F]">
                            <h1 className="text-xl font-serif mb-3">Le Fidgette</h1>
                            <p className="text-xs opacity-90 mb-6 text-balance">Creating natural shapes inspired by the natural world.</p>
                        </div>

                        {/* "View Work" Button */}
                        <div className="w-24 bg-[#8E837D] p-2 text-center cursor-pointer hover:bg-opacity-90 transition-opacity mb-12">
                            <p className="text-[10px] text-white font-medium tracking-wider">VIEW WORK</p>
                        </div>
                        {/* Three-column minimalist text */}
                        <div className={`grid w-full text-[#3C342F] ${isMobileWidth ? 'grid-cols-1 gap-4' : 'grid-cols-3 gap-8 max-w-120'}`}>
```

## Overview

File located at `apps/web/client/src/app/_components/landing-page/feature-blocks/responsive-website.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
