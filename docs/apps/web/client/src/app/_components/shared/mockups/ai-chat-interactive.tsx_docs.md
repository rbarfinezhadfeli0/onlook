# Documentation: ai-chat-interactive.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/_components/shared/mockups/ai-chat-interactive.tsx`
- **Type**: TypeScript
- **Size**: 6600 bytes
- **Lines**: 162

## Source Preview

```tsx
import { Icons } from '@onlook/ui/icons';
import React, { useState } from 'react';

const chatMessages = [
  { sender: 'user', type: 'text', text: 'Design me an inventory tracker website for my Cafe' },
  { sender: 'ai', type: 'text', text: 'Absolutely! Let\'s start by getting the general layout in place with a top navigation bar and a main content area.' },
  { sender: 'ai', type: 'tool', tool: 'Generate code', toolName: 'generateCode', args: { style: 'modern', color: 'blue' }},
];

const PRESET_SENTENCE = "Add a section for baristas to upsell new seasonal flavors";

function UserMessage({ text }: { text: string }) {
  return (
    <div className="relative group w-full flex flex-row justify-end px-2">
      <div className="w-[80%] flex flex-col ml-8 p-2 rounded-lg shadow-sm rounded-br-none border-[0.5px] bg-background-secondary text-foreground-secondary relative">
        <div className="text-small">{text ?? ''}</div>
      </div>
    </div>
  );
}

function AiMessage({ text }: { text: string }) {
  return (
    <div className="relative group w-full flex flex-row justify-start px-2">
      <div className="w-[90%] flex flex-col mr-8 p-1 rounded-lg shadow-sm rounded-bl-none bg-none text-foreground-primary relative">
        <div className="text-small mt-1">{text ?? ''}</div>
      </div>
    </div>
  );
}

function ToolCallDisplay({ toolName }: { toolName: string }) {
  return (
    <div className="px-2">
      <div className="border rounded-lg bg-background-onlook/20 relative">
        <div className="flex items-center justify-between text-foreground-secondary transition-colors pl-3 py-2">
          <div className="flex items-center gap-2">
            <Icons.LoadingSpinner className="h-4 w-4 text-foreground-secondary animate-spin" />
            <span className="text-small pointer-events-none select-none bg-gradient-to-l from-white/20 via-white/90 to-white/20 bg-[length:200%_100%] bg-clip-text text-transparent animate-shimmer filter drop-shadow-[0_0_14px_rgba(255,255,255,1)]">
              Website.tsx
            </span>
          </div>
          <Icons.ChevronDown className="h-4 w-4 text-foreground-tertiary mr-2" />
        </div>
      </div>
    </div>
  );
}

export function AiChatInteractive() {
  const [displayedText, setDisplayedText] = useState('');
  const [currentIndex, setCurrentIndex] = useState(0);

  const handleInputChange = (e: React.ChangeEvent<HTMLTextAreaElement>) => {
    const input = e.target.value;
    
    if (input.length > displayedText.length) {
      const newIndex = Math.min(currentIndex + 1, PRESET_SENTENCE.length);
      setCurrentIndex(newIndex);
      setDisplayedText(PRESET_SENTENCE.slice(0, newIndex));
    }
    else if (input.length < displayedText.length) {
      const newIndex = Math.max(currentIndex - 1, 0);
      setCurrentIndex(newIndex);
      setDisplayedText(PRESET_SENTENCE.slice(0, newIndex));
    }
  };

  const handleKeyDown = (e: React.KeyboardEvent<HTMLTextAreaElement>) => {
    if (e.key === 'Enter') {
      e.preventDefault();
      setCurrentIndex(0);
      setDisplayedText('');
      return;
    }
    
    if (e.key === 'Backspace' && (e.metaKey || e.altKey)) {
      e.preventDefault();
      
      if (e.metaKey) {
        setCurrentIndex(0);
        setDisplayedText('');
      } else if (e.altKey) {
        const words = PRESET_SENTENCE.slice(0, currentIndex).split(' ');
        if (words.length > 1) {
          words.pop();
          const newText = words.join(' ');
          const newIndex = newText.length;
          setCurrentIndex(newIndex);
          setDisplayedText(newText);
        } else {
          setCurrentIndex(0);
          setDisplayedText('');
        }
      }
      return;
    }
    
    if (e.key !== 'Backspace' && e.key !== 'Delete' && e.key.length === 1) {
      e.preventDefault();
```

## Overview

File located at `apps/web/client/src/app/_components/shared/mockups/ai-chat-interactive.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
