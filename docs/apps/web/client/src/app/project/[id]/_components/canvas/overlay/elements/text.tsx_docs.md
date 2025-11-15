# Documentation: text.tsx

## File Metadata
- **Path**: `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/text.tsx`
- **Type**: TypeScript
- **Size**: 7023 bytes
- **Lines**: 188

## Source Preview

```tsx
import { useEditorEngine } from '@/components/store/editor';
import {
    applyStylesToEditor,
    createEditorPlugins,
    schema,
} from '@/components/store/editor/overlay/prosemirror';
import { EditorAttributes } from '@onlook/constants';
import { colors } from '@onlook/ui/tokens';
import { observer } from 'mobx-react-lite';
import { EditorState, Selection, TextSelection } from 'prosemirror-state';
import { EditorView } from 'prosemirror-view';
import { useEffect, useRef } from 'react';

const contentHelpers = {
    // Convert content with newlines to ProseMirror nodes
    createNodesFromContent: (content: string) => {
        if (!content) return [];

        const lines = content.split('\n');
        const nodes = [];

        for (let i = 0; i < lines.length; i++) {
            if (lines[i] || i === 0) {
                nodes.push(schema.text(lines[i] || ''));
            }
            if (i < lines.length - 1) {
                const hardBreakNode = schema.nodes.hard_break;
                if (hardBreakNode) {
                    nodes.push(hardBreakNode.create());
                }
            }
        }
        return nodes;
    },

    // Convert ProseMirror document to text with newlines
    extractContentWithNewlines: (view: EditorView) => {
        let content = '';
        view.state.doc.descendants((node) => {
            if (node.type.name === 'text' && node.text) {
                content += node.text || '';
            } else if (node.type.name === 'hard_break') {
                content += '\n';
            }
        });
        return content;
    }
};

export const TextEditor = observer(() => {
    const editorEngine = useEditorEngine();
    const overlayState = editorEngine.overlay.state;
    const isDisabled = false;
    const editorRef = useRef<HTMLDivElement>(null);
    const editorViewRef = useRef<EditorView | null>(null);
    const onChangeRef = useRef<((content: string) => void) | undefined>(undefined);
    const onStopRef = useRef<(() => void) | undefined>(undefined);
    if (!overlayState.textEditor) {
        return null;
    }
    const { rect, styles, onChange, onStop, isComponent, content } = overlayState.textEditor;

    // Update callback refs
    onChangeRef.current = onChange;
    onStopRef.current = onStop;

    // Initialize ProseMirror (only when component mounts)
    useEffect(() => {
        if (!editorRef.current) {
            return;
        }

        const state = EditorState.create({
            schema,
            plugins: createEditorPlugins(() => onStopRef.current?.(), () => onStopRef.current?.()),
        });

        const view = new EditorView(editorRef.current, {
            state,
            editable: () => !isDisabled,
            dispatchTransaction: (transaction) => {
                const newState = view.state.apply(transaction);
                view.updateState(newState);
                if (onChangeRef.current && transaction.docChanged) {
                    const textContent = contentHelpers.extractContentWithNewlines(view);
                    onChangeRef.current(textContent);
                }
            },
            attributes: {
                style: 'height: 100%; padding: 0; margin: 0; box-sizing: border-box; overflow: hidden;',
            },
        });

        editorViewRef.current = view;

        // Set initial content with proper line break handling
        const nodes = contentHelpers.createNodesFromContent(content);
        const paragraph = schema.node('paragraph', null, nodes);
        const newDoc = schema.node('doc', null, [paragraph]);
        const tr = view.state.tr.replaceWith(0, view.state.doc.content.size, newDoc.content);
```

## Overview

File located at `apps/web/client/src/app/project/[id]/_components/canvas/overlay/elements/text.tsx` in the Onlook repository.

---
**Generated**: 2025-11-15
