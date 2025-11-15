# Documentation: components.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/landing-page/feature-blocks/components.tsx`
- **Type**: TypeScript
- **Size**: 21270 bytes
- **Lines**: 267

## Source Preview

```tsx
import { Icons } from '@onlook/ui/icons';
import React from 'react';

export function ComponentsBlock() {
    return (
        <div className="flex flex-col gap-4">
            {/* Custom Components Menu + Calendar Preview */}
            <div className="flex flex-row gap-8 relative min-h-[400px] overflow-hidden bg-background-onlook/80 rounded-lg">
                {/* Left menu container with grey background and overflow hidden */}
                <div className="w-56 h-100 rounded-xl overflow-hidden absolute lg:left-1/20 md:left-1/30 left-1/8 top-12 flex flex-col items-center justify-start bg-black border-[0.5px] border-foreground-primary/20">
                    <p className="text-foreground-primary text-regular font-light w-full text-left px-3 py-2 border-b-[0.5px] border-foreground-primary/20">Components</p>
                    <div className="grid grid-cols-2 grid-rows-3 gap-6 w-full h-full p-4">
                        {[
                            { label: 'Calendar', selected: true },
                            { label: 'Card', selected: false },
                            { label: 'Carousel', selected: false },                            
                            { label: 'Chart', selected: false },
                            { label: 'Table', selected: false },
                            { label: 'Weather', selected: false },
                            
                        ].map((item, idx) => (
                            <div key={item.label} className="flex flex-col items-center w-full">
                                <div
                                    className={
                                        `w-24 h-24 rounded-xs mb-1.5 flex items-center justify-center bg-background-secondary transition-all ` +
                                        (item.selected
                                            ? 'outline outline-1 outline-purple-400 outline-offset-2'
                                            : '')
                                    }
                                >
                                    {/* Custom component previews */}
                                    {item.label === 'Calendar' && (
                                        <div className="w-16 h-fit bg-black rounded-[4px] p-1.5 select-none" style={{ fontSize: '3px' }}>
                                            {/* Mini calendar header */}
                                            <div className="flex items-center justify-between mb-1 mx-0.5">
                                                <Icons.ArrowLeft className="w-1 h-1 text-foreground-primary" />
                                                <div className="flex gap-0.5">
                                                    <div className="px-0.5 py-0.5 rounded-[1px] bg-zinc-800 text-white text-[3px]">
                                                        {new Date().toLocaleString('default', { month: 'short' })}
                                                    </div>
                                                    <div className="px-0.5 py-0.5 rounded-[1px] bg-zinc-800 text-white text-[3px]">
                                                        {new Date().getFullYear()}
                                                    </div>
                                                </div>
                                                <Icons.ArrowRight className="w-1 h-1 text-foreground-primary" />
                                            </div>
                                            {/* Mini calendar grid */}
                                            <div className="grid grid-cols-7 gap-[0.5px] text-center text-zinc-500 text-[3px] mb-0.5">
                                                {["S","M","T","W","T","F","S"].map((d, index) => <div key={`mini-${d}-${index}`}>{d}</div>)}
                                            </div>
                                            <div className="grid grid-cols-7 gap-[0.5px] text-center">
                                                {(() => {
                                                    const today = new Date();
                                                    const currentMonth = today.getMonth();
                                                    const currentYear = today.getFullYear();
                                                    const firstDay = new Date(currentYear, currentMonth, 1);
                                                    const lastDay = new Date(currentYear, currentMonth + 1, 0);
                                                    const daysInMonth = lastDay.getDate();
                                                    const startingDay = firstDay.getDay();
                                                    
                                                    return Array.from({length: 35}, (_,i) => {
                                                        const day = i - startingDay + 1;
                                                        const isToday = day === today.getDate() && currentMonth === today.getMonth() && currentYear === today.getFullYear();
                                                        
                                                        if (day < 1 || day > daysInMonth) return <div key={i}></div>;
                                                        
                                                        return (
                                                            <div
                                                                key={i}
                                                                className={`py-[0.5px] rounded-[4px] text-[3px] ${
                                                                    isToday ? 'bg-white text-black font-bold' : 'text-zinc-300'
                                                                }`}
                                                            >
                                                                {day}
                                                            </div>
                                                        );
                                                    });
                                                })()}
                                            </div>
                                        </div>
                                    )}
                                    {item.label === 'Card' && (
                                        <div className="w-18 h-18 bg-black rounded-[4px] p-1.5 flex flex-col gap-[1.5px] select-none" style={{ fontSize: '3.5px' }}>
                                            {/* Header */}
                                            <div className="flex items-center justify-between mb-0.5">
                                                <span className="text-white font-semibold">Login</span>
                                                <span className="text-zinc-400">Sign Up</span>
                                            </div>
                                            <span className="text-zinc-400 mb-0.5">Enter your email below</span>
                                            {/* Email field */}
                                            <div className="text-zinc-400 mb-0.5">Email</div>
                                            <div className="w-full h-2 bg-zinc-800 rounded-[1px] flex items-center px-0.5 text-zinc-500">m@example.com</div>
                                            {/* Password field */}
                                            <div className="flex items-center justify-between mt-0.5">
                                                <span className="text-zinc-400">Password</span>
                                                <span className="text-zinc-500">Forgot?</span>
                                            </div>
                                            <div className="w-full h-2 bg-zinc-800 rounded-[1px] mb-0.5"></div>
                                            {/* Login button */}
                                            <div className="w-full h-2 bg-white rounded-[1px] text-black flex items-center justify-center font-semibold mb-0.5">Login</div>
```

## Overview

File located at `apps/web/client/src/app/_components/landing-page/feature-blocks/components.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
