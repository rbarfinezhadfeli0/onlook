# Documentation: code-editor.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/file-content/code-editor.tsx`
- **Type**: TypeScript
- **Size**: 9253 bytes
- **Lines**: 219

## Source Preview

```tsx
import { EditorView, keymap, ViewUpdate } from '@codemirror/view';
import type { CodeNavigationTarget } from '@onlook/models';
import { convertToBase64DataUrl, getMimeType, isVideoFile } from '@onlook/utility';
import CodeMirror from '@uiw/react-codemirror';
import { type RefObject, useEffect, useMemo, useRef, useState } from 'react';
import type { BinaryEditorFile, EditorFile } from '../shared/types';
import { getBasicSetup, getExtensions, highlightElementRange, scrollToLineColumn } from './code-mirror-config';
import { FloatingAddToChatButton } from './floating-add-to-chat-button';

interface CodeEditorProps {
    file: EditorFile;
    isActive: boolean;
    navigationTarget: CodeNavigationTarget | null;
    editorViewsRef: RefObject<Map<string, EditorView>>;
    onSaveFile: () => Promise<void>;
    onUpdateFileContent: (fileId: string, content: string) => void;
    onSelectionChange?: (selection: { from: number; to: number; text: string } | null) => void;
    onAddSelectionToChat?: (selection: { from: number; to: number; text: string }) => void;
    onFocusChatInput?: () => void;
}

export const CodeEditor = ({
    file,
    isActive,
    navigationTarget,
    editorViewsRef,
    onSaveFile,
    onUpdateFileContent,
    onSelectionChange,
    onAddSelectionToChat,
    onFocusChatInput,
}: CodeEditorProps) => {
    const [currentSelection, setCurrentSelection] = useState<{ from: number; to: number; text: string } | null>(null);
    const [selectionAddedToChat, setSelectionAddedToChat] = useState(false);
    const [showButton, setShowButton] = useState(false);
    const lastNavigationTargetRef = useRef<CodeNavigationTarget | null>(null);

    const getFileUrl = (file: BinaryEditorFile) => {
        const mime = getMimeType(file.path.toLowerCase());
        return convertToBase64DataUrl(file.content, mime);
    };

    const selectionExtension = useMemo(() => {
        return [
            EditorView.updateListener.of((update: ViewUpdate) => {
                if (update.selectionSet) {
                    const selection = update.state.selection.main;
                    const selectedText = update.state.sliceDoc(selection.from, selection.to);

                    if (selection.from !== selection.to) {
                        const selectionData = {
                            from: selection.from,
                            to: selection.to,
                            text: selectedText
                        };
                        setCurrentSelection(selectionData);
                        setSelectionAddedToChat(false); // Reset the flag for new selection
                        setShowButton(false); // Hide button during selection
                        onSelectionChange?.(selectionData);
                    } else {
                        setCurrentSelection(null);
                        setSelectionAddedToChat(false); // Reset when selection is cleared
                        setShowButton(false); // Hide button when no selection
                        onSelectionChange?.(null);
                    }
                }
            }),
            // Add mousedown listener to hide button when starting selection
            EditorView.domEventHandlers({
                mousedown: () => {
                    setShowButton(false);
                    return false;
                },
                mouseup: () => {
                    // Show button after mouse release if there's a selection
                    setTimeout(() => {
                        setShowButton(true);
                    }, 0);
                    return false;
                }
            }),
            // Add CMD+L keyboard shortcut
            keymap.of([
                {
                    key: 'Mod-l',
                    run: (view) => {
                        const selection = view.state.selection.main;
                        if (selection.from !== selection.to) {
                            const selectedText = view.state.sliceDoc(selection.from, selection.to);
                            const selectionData = {
                                from: selection.from,
                                to: selection.to,
                                text: selectedText
                            };
                            onAddSelectionToChat?.(selectionData);
                            setSelectionAddedToChat(true); // Mark as added to chat
                            onFocusChatInput?.(); // Focus chat input
                            return true;
                        }
                        return false;
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/left-panel/code-panel/code-tab/file-content/code-editor.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
