# Documentation: onlook-interface-mockup.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/landing-page/onlook-interface-mockup.tsx`
- **Type**: TypeScript
- **Size**: 31477 bytes
- **Lines**: 454

## Source Preview

```tsx
'use client';

import { Icons } from '@onlook/ui/icons';
import { NodeIcon } from '@onlook/ui/node-icon';
import { cn } from '@onlook/ui/utils';
import React, { useState } from 'react';
import { DesignMockup, DesignMockupMobile } from './design-mockup/design-mockup';

// Notes Component for Villainstagram
function NotesComponent() {
    const notes = [
        "Implement evil pin creation (mwahaha)",
        "Add 'light mode' (begrudgingly)",
        "Build villain-to-villain messaging (evil DMs)",
        "Create villain collaboration boards",
        "Add villain lair location sharing (evil meetups)",
        "Create devious recommendation page",
    ];

    return (
        <div className="bg-black/80 backdrop-blur-sm border border-foreground-secondary/20 rounded-lg p-3 w-96 min-w-64 h-fit mt-10">
            <div className="flex items-center gap-2 mb-1">
                <h3 className="text-foreground-secondary text-xs font-mono">Villainterest - Product Notes</h3>
            </div>
            <div className="space-y-2">
                {notes.map((note, index) => (
                    <div key={index} className="flex items-start gap-2 text-[10px]">
                        <div className="w-1.5 h-1.5 bg-gray-500 rounded-full mt-1.5 flex-shrink-0"></div>
                        <span className={`leading-relaxed font-mono ${index < 3 ? 'text-gray-500 line-through' : 'text-gray-300'}`}>{note}</span>
                    </div>
                ))}
            </div>
        </div>
    );
}

// --- Chat mockup code from AiChatPreviewBlock ---
const chatMessages = [
    { sender: 'user', type: 'text', text: 'The masonry layout is breaking on mobile - can you fix the responsive columns?' },
    { sender: 'ai', type: 'text', text: "I see the issue! The CSS columns aren't adapting properly to smaller screens. Let me update the responsive breakpoints and add proper mobile optimization." },
    { sender: 'ai', type: 'tool', tool: 'Generate code', toolName: 'generateCode', args: { component: 'ImageGrid', fix: 'mobile-responsive' } },
];
const PRESET_SENTENCE = "Add a villain verification badge system";
function UserMessage({ text }: { text: string }) {
    return (
        <div className="relative group w-full flex flex-row justify-end px-2">
            <div className="w-[80%] flex flex-col ml-8 p-2 rounded-lg shadow-sm rounded-br-none border-[0.5px] bg-background-secondary text-foreground-secondary relative">
                <div className="text-xs font-light">{text ?? ''}</div>
            </div>
        </div>
    );
}
function AiMessage({ text }: { text: string }) {
    return (
        <div className="relative group w-full flex flex-row justify-start px-2">
            <div className="w-[90%] flex flex-col mr-8 p-1 rounded-lg shadow-sm rounded-bl-none bg-none text-foreground-primary relative">
                <div className="text-xs leading-4.5 font-light mt-1">{text ?? ''}</div>
            </div>
        </div>
    );
}
function ToolCallDisplay({ toolName }: { toolName: string }) {
    return (
        <div className="px-2">
            <div className="border rounded-lg bg-black/40 backdrop-blur-lg relative">
                <div className="flex items-center justify-between text-foreground-secondary transition-colors pl-3 py-2">
                    <div className="flex items-center gap-2">
                        <Icons.LoadingSpinner className="h-4 w-4 text-foreground-secondary animate-spin" />
                        <span className="text-xs pointer-events-none select-none bg-gradient-to-l from-white/20 via-white/90 to-white/20 bg-[length:200%_100%] bg-clip-text text-transparent animate-shimmer filter drop-shadow-[0_0_14px_rgba(255,255,255,1)]">
                            Website.tsx
                        </span>
                    </div>
                    <Icons.ChevronDown className="h-4 w-4 text-foreground-tertiary mr-2" />
                </div>
            </div>
        </div>
    );
}
// --- End chat mockup code ---

export function OnlookInterfaceMockup() {
    const [isVisible, setIsVisible] = useState(false);

    // Trigger animation after a delay to match jumbotron text timing
    React.useEffect(() => {
        const timer = setTimeout(() => {
            setIsVisible(true);
        }, 1200); // Delay to allow jumbotron text to animate first

        return () => clearTimeout(timer);
    }, []);

    // For the mockup, the chat input is static (not interactive)
    const displayedText = PRESET_SENTENCE;
    const currentIndex = PRESET_SENTENCE.length;

    // Mock data for layers panel
    const mockLayers = [
        { id: '1', name: 'Design Mockup Container', tagName: 'DIV', selected: false, level: 0, isInstance: false },
        { id: '1.1', name: 'Top Navigation Bar', tagName: 'COMPONENT', selected: false, level: 1, isInstance: false },
```

## Overview

File located at `apps/web/client/src/app/_components/landing-page/onlook-interface-mockup.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
