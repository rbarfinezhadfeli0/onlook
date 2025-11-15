# Documentation: user-message.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/chat-messages/user-message.tsx`
- **Type**: TypeScript
- **Size**: 14453 bytes
- **Lines**: 333

## Source Preview

```tsx
import React, { memo, useEffect, useRef, useState } from 'react';
import { nanoid } from 'nanoid';

import type { ChatMessage, GitMessageCheckpoint } from '@onlook/models';
import { ChatType, MessageCheckpointType } from '@onlook/models';
import { Button } from '@onlook/ui/button';
import {
    DropdownMenu,
    DropdownMenuContent,
    DropdownMenuItem,
    DropdownMenuLabel,
    DropdownMenuSeparator,
    DropdownMenuTrigger,
} from '@onlook/ui/dropdown-menu';
import { Icons } from '@onlook/ui/icons';
import { toast } from '@onlook/ui/sonner';
import { Textarea } from '@onlook/ui/textarea';
import { Tooltip, TooltipContent, TooltipTrigger } from '@onlook/ui/tooltip';
import { cn } from '@onlook/ui/utils';

import type { EditMessage } from '@/app/project/[id]/_hooks/use-chat';
import { useEditorEngine } from '@/components/store/editor';
import { restoreCheckpoint } from '@/components/store/editor/git';
import { observer } from 'mobx-react-lite';
import { SentContextPill } from '../context-pills/sent-context-pill';
import { MessageContent } from './message-content';
import { MultiBranchRevertModal } from './multi-branch-revert-modal';

interface UserMessageProps {
    onEditMessage: EditMessage;
    message: ChatMessage;
}

export const getUserMessageContent = (message: ChatMessage) => {
    return message.parts
        .map((part) => {
            if (part.type === 'text') {
                return part.text;
            }
            return '';
        })
        .join('');
};

const UserMessageComponent = ({ onEditMessage, message }: UserMessageProps) => {
    const editorEngine = useEditorEngine();
    const [isCopied, setIsCopied] = useState(false);
    const [isEditing, setIsEditing] = useState(false);
    const [editValue, setEditValue] = useState('');
    const [isComposing, setIsComposing] = useState(false);
    const [isRestoring, setIsRestoring] = useState(false);
    const [isMultiBranchModalOpen, setIsMultiBranchModalOpen] = useState(false);

    const textareaRef = useRef<HTMLTextAreaElement>(null);
    const gitCheckpoints =
        message.metadata?.checkpoints?.filter((s) => s.type === MessageCheckpointType.GIT) ?? [];

    // Legacy checkpoints (created before multi-branch support) don't have branchId.
    // If any exist, fall back to simple single-branch restore UI.
    const hasLegacyCheckpoints = gitCheckpoints.some((cp) => !cp.branchId);

    useEffect(() => {
        if (isEditing && textareaRef.current) {
            textareaRef.current.focus();
            if (editValue === getUserMessageContent(message)) {
                textareaRef.current.setSelectionRange(editValue.length, editValue.length);
            }
        }
    }, [isEditing]);

    const handleEditClick = () => {
        setEditValue(getUserMessageContent(message));
        setIsEditing(true);
    };

    const handleCancel = () => {
        setIsEditing(false);
        setEditValue('');
    };

    const handleKeyDown = (e: React.KeyboardEvent<HTMLTextAreaElement>) => {
        if (e.key === 'Enter' && !e.shiftKey && !isComposing) {
            e.preventDefault();
            void handleSubmit();
        } else if (e.key === 'Escape') {
            e.preventDefault();
            handleCancel();
        }
    };

    async function handleCopyClick() {
        const text = getUserMessageContent(message);
        await navigator.clipboard.writeText(text);
        setIsCopied(true);
        setTimeout(() => setIsCopied(false), 2000);
    }

    const handleSubmit = async () => {
        setIsEditing(false);
        await sendMessage(editValue);
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/chat-messages/user-message.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
