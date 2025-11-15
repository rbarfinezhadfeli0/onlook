# Documentation: index.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/chat-input/index.tsx`
- **Type**: TypeScript
- **Size**: 20619 bytes
- **Lines**: 489

## Source Preview

```tsx
'use client';

import { useEffect, useMemo, useRef, useState } from 'react';
import { observer } from 'mobx-react-lite';
import { useTranslations } from 'next-intl';
import { v4 as uuidv4 } from 'uuid';
import { z } from 'zod';

import type { ChatMessage, ImageMessageContext, QueuedMessage } from '@onlook/models';
import { ChatType } from '@onlook/models';
import { MessageContextType } from '@onlook/models/chat';
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';
import { toast } from '@onlook/ui/sonner';
import { Textarea } from '@onlook/ui/textarea';
import { Tooltip, TooltipContent, TooltipTrigger } from '@onlook/ui/tooltip';
import { cn } from '@onlook/ui/utils';
import { compressImageInBrowser, convertToBase64DataUrl } from '@onlook/utility';

import type { SendMessage } from '@/app/project/[id]/_hooks/use-chat';
import { useEditorEngine } from '@/components/store/editor';
import { FOCUS_CHAT_INPUT_EVENT } from '@/components/store/editor/chat';
import { transKeys } from '@/i18n/keys';
import { validateImageLimit } from '../context-pills/helpers';
import { InputContextPills } from '../context-pills/input-context-pills';
import { type SuggestionsRef } from '../suggestions';
import { ActionButtons } from './action-buttons';
import { ChatContextWindow } from './chat-context';
import { ChatModeToggle } from './chat-mode-toggle';
import { QueueItems } from './queue-items';

interface ChatInputProps {
    messages: ChatMessage[];
    isStreaming: boolean;
    onStop: () => Promise<void>;
    onSendMessage: SendMessage;
    queuedMessages: QueuedMessage[];
    removeFromQueue: (id: string) => void;
}

const imageDragDataSchema = z.object({
    type: z.literal('image'),
    originPath: z.string(),
    fileName: z.string(),
    mimeType: z.string(),
});

export const ChatInput = observer(
    ({
        messages,
        isStreaming,
        onStop,
        onSendMessage,
        queuedMessages,
        removeFromQueue,
    }: ChatInputProps) => {
        const editorEngine = useEditorEngine();
        const t = useTranslations();
        const textareaRef = useRef<HTMLTextAreaElement>(null);
        const [isComposing, setIsComposing] = useState(false);
        const [actionTooltipOpen, setActionTooltipOpen] = useState(false);
        const [isDragging, setIsDragging] = useState(false);
        const chatMode = editorEngine.state.chatMode;
        const [inputValue, setInputValue] = useState('');
        const lastUsageMessage = useMemo(
            () => messages.findLast((msg) => msg.metadata?.usage),
            [messages],
        );

        const focusInput = () => {
            requestAnimationFrame(() => {
                textareaRef.current?.focus();
            });
        };

        useEffect(() => {
            if (textareaRef.current && !isStreaming) {
                focusInput();
            }
        }, [isStreaming, messages]);

        useEffect(() => {
            const focusHandler = () => {
                if (textareaRef.current && !isStreaming) {
                    focusInput();
                }
            };

            window.addEventListener(FOCUS_CHAT_INPUT_EVENT, focusHandler);
            return () => window.removeEventListener(FOCUS_CHAT_INPUT_EVENT, focusHandler);
        }, []);

        useEffect(() => {
            const handleGlobalKeyDown = (e: KeyboardEvent) => {
                if (e.key === 'Enter' && suggestionRef.current?.handleEnterSelection()) {
                    e.preventDefault();
                    e.stopPropagation();
                    // Stop the event from bubbling to the canvas
                    e.stopImmediatePropagation();
                    // Handle the suggestion selection
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/chat-input/index.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
