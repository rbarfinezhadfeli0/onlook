# Documentation: suggestions.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/suggestions.tsx`
- **Type**: TypeScript
- **Size**: 5978 bytes
- **Lines**: 140

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import { api } from '@/trpc/react';
import type { ChatSuggestion } from '@onlook/models';
import { Icons } from '@onlook/ui/icons';
import { observer } from 'mobx-react-lite';
import { motion } from 'motion/react';
import { forwardRef, useImperativeHandle, useRef, useState } from 'react';

export interface SuggestionsRef {
    handleTabNavigation: (reverse: boolean) => boolean;
    handleEnterSelection: () => boolean;
}

export const Suggestions = observer(
    forwardRef<
        SuggestionsRef,
        {
            suggestions: ChatSuggestion[];
            isStreaming: boolean;
            disabled: boolean;
            inputValue: string;
            setInput: (input: string) => void;
            onSuggestionFocus?: (isFocused: boolean) => void;
        }
    >(({ suggestions, isStreaming, disabled, inputValue, setInput, onSuggestionFocus }, ref) => {
        const editorEngine = useEditorEngine();
        const { data: settings } = api.user.settings.get.useQuery();
        const [focusedIndex, setFocusedIndex] = useState<number>(-1);
        const buttonRefs = useRef<(HTMLButtonElement | null)[]>([]);

        const shouldHideSuggestions =
            suggestions.length === 0 ||
            isStreaming ||
            !settings?.chat?.showSuggestions ||
            disabled ||
            inputValue.trim().length > 0 ||
            editorEngine.branches.getAllErrors().length > 0;

        const handleTabNavigation = (reverse: boolean) => {
            if (shouldHideSuggestions || suggestions.length === 0) {
                return false;
            }

            // Calculate next index
            const defaultIndex = reverse ? suggestions.length - 1 : 0;
            const nextIndex = focusedIndex === -1 ? defaultIndex : focusedIndex + 1;

            // If we would exceed the suggestions, return false to move to chat input
            if (nextIndex >= suggestions.length) {
                buttonRefs.current[focusedIndex]?.blur();
                setFocusedIndex(-1);
                onSuggestionFocus?.(false);
                return false;
            }

            // Force blur current button before focusing next
            if (focusedIndex !== -1) {
                buttonRefs.current[focusedIndex]?.blur();
            }
            // Force focus next button
            buttonRefs.current[nextIndex]?.focus();
            setFocusedIndex(nextIndex);
            onSuggestionFocus?.(true);
            return true;
        };

        const handleEnterSelection = () => {
            if (focusedIndex === -1 || shouldHideSuggestions || !suggestions[focusedIndex]) {
                return false;
            }
            setInput(suggestions[focusedIndex].prompt);
            setFocusedIndex(-1);
            onSuggestionFocus?.(false);
            return true;
        };

        useImperativeHandle(ref, () => ({
            handleTabNavigation,
            handleEnterSelection,
        }));

        return (
            <motion.div
                tabIndex={-1}
                className="flex flex-col overflow-hidden"
                animate={{ height: shouldHideSuggestions ? 0 : 'auto' }}
                initial={false}
                transition={{ duration: 0.3, ease: 'easeOut' }}
            >
                <motion.div
                    tabIndex={-1}
                    className="flex flex-col gap-2 p-2"
                    animate={{ opacity: shouldHideSuggestions ? 0 : 1 }}
                    initial={false}
                    transition={{ duration: 0.2 }}
                >
                    {suggestions.map((suggestion, index) => (
                        <motion.button
                            ref={(el) => {
                                buttonRefs.current[index] = el;
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/right-panel/chat-tab/suggestions.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
