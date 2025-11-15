# Documentation: chat.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/buttons/chat.tsx`
- **Type**: TypeScript
- **Size**: 7937 bytes
- **Lines**: 162

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { transKeys } from '@/i18n/keys';
import { ChatType } from '@onlook/models';
import { Button } from '@onlook/ui/button';
import { Icons } from '@onlook/ui/icons';
import { toast } from '@onlook/ui/sonner';
import { Textarea } from '@onlook/ui/textarea';
import { cn } from '@onlook/ui/utils';
import { observer } from 'mobx-react-lite';
import { useTranslations } from 'next-intl';
import { useRef, useState, type SetStateAction } from 'react';
import { DEFAULT_INPUT_STATE, DIMENSIONS, type InputState } from './helpers';

export const OverlayChatInput = observer(({
    inputState,
    setInputState,
}: {
    inputState: InputState,
    setInputState: (value: SetStateAction<InputState>) => void,
}) => {
    const editorEngine = useEditorEngine();
    const t = useTranslations();
    const [isComposing, setIsComposing] = useState(false);
    const textareaRef = useRef<HTMLTextAreaElement>(null);

    const handleSubmit = async () => {
        toast.promise(async () => {
            void editorEngine.chat.sendMessage(inputState.value, ChatType.EDIT);
        }, {
            loading: 'Sending message...',
            success: 'Message sent',
            error: 'Failed to send message',
        });

        setInputState(DEFAULT_INPUT_STATE);
    };

    return (
        <div
            className={cn(
                'rounded-xl backdrop-blur-lg transition-all duration-300',
                'shadow-xl shadow-background-secondary/50',
                inputState.isInputting
                    ? 'bg-background/80 border shadow-xl shadow-background-secondary/50 p-1'
                    : 'bg-background-secondary/85 dark:bg-background/85 border-foreground-secondary/20 hover:border-foreground-secondary/50 p-0.5',
                'border flex relative',
            )}
        >
            {!inputState.isInputting ? (
                // Chat Button
                <button
                    onClick={() => setInputState((prev) => ({ ...prev, isInputting: true }))}
                    className="rounded-lg hover:text-foreground-primary transition-colors px-2.5 py-1.5 flex flex-row items-center gap-2 w-full"
                >
                    <Icons.Sparkles className="w-4 h-4" />
                    <span className="text-mini !font-medium whitespace-nowrap">
                        {t(transKeys.editor.panels.edit.tabs.chat.miniChat.button)}
                    </span>
                </button>
            ) : (
                // Input Field
                <div className="flex flex-row items-center gap-1 w-[280px] relative">
                    <Button
                        size="icon"
                        onClick={() =>
                            setInputState((prev) => ({
                                ...prev,
                                isInputting: false,
                                value: '',
                            }))
                        }
                        className={cn(
                            'group h-6 w-6 absolute left-1 top-1 z-10 border-none shadow-none bg-transparent hover:bg-transparent',
                            'transition-all duration-200',
                            inputState.value.trim().length >= DIMENSIONS.minCharsToSubmit
                                ? 'opacity-0 -translate-x-2 scale-75 pointer-events-none'
                                : 'opacity-100 translate-x-0 scale-100 pointer-events-auto',
                        )}
                        disabled={inputState.isSubmitting}
                    >
                        <Icons.CrossS className="h-4 w-4 text-foreground-secondary group-hover:text-foreground transition-colors" />
                    </Button>
                    <Textarea
                        id="chat-input"
                        aria-label="Chat message input"
                        ref={textareaRef}
                        className={cn(
                            'w-full !text-xs break-words focus-visible:!ring-0 resize-none shadow-none !border-[0.5px] rounded-lg',
                            'transition-all duration-150 ease-in-out',
                            'pr-10 backdrop-blur-lg',
                            inputState.value.trim().length >= DIMENSIONS.minCharsToSubmit
                                ? '!pl-2'
                                : '!pl-8',
                            '!bg-background-secondary/75 text-foreground-primary !border-background-secondary/75',
                            'max-h-[80px] caret-[#FA003C]',
                            'selection:bg-[#FA003C]/30 selection:text-[#FA003C]',
                            '!min-h-0',
                        )}
                        value={inputState.value}
                        onChange={(e) => {
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/buttons/chat.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
