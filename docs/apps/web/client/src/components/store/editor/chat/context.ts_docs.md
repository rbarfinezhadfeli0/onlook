# Documentation: context.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/chat/context.ts`
- **Type**: TypeScript
- **Size**: 17488 bytes
- **Lines**: 441

## Source Preview

```ts
import { ChatType, type DomElement } from '@onlook/models';
import {
    MessageContextType,
    type AgentRuleMessageContext,
    type BranchMessageContext,
    type ErrorMessageContext,
    type FileMessageContext,
    type HighlightMessageContext,
    type MessageContext
} from '@onlook/models/chat';
import { assertNever, type ParsedError } from '@onlook/utility';
import { makeAutoObservable, reaction } from 'mobx';
import { type EditorEngine } from '../engine';
import { type FrameData } from '../frames';

export class ChatContext {
    private _context: MessageContext[] = [];
    private selectedReactionDisposer?: () => void;

    constructor(private editorEngine: EditorEngine) {
        makeAutoObservable(this);
    }

    init() {
        this.selectedReactionDisposer = reaction(
            () => ({
                elements: this.editorEngine.elements.selected,
                frames: this.editorEngine.frames.selected,
            }),
            (
                { elements, frames },
            ) => {
                this.generateContextFromReaction({ elements, frames }).then((context) => {
                    // Preserve some context when edited element changes
                    const allHighlights = this._context.filter(c => c.type === MessageContextType.HIGHLIGHT);
                    const manualCodeEditorHighlights = allHighlights.filter(c => c.oid === undefined);
                    const existingImages = this._context.filter(
                        (c) => c.type === MessageContextType.IMAGE
                    );
                    this.context = [...context, ...manualCodeEditorHighlights, ...existingImages];
                });
            },
        );
    }

    get context(): MessageContext[] {
        return this._context;
    }

    set context(context: MessageContext[]) {
        this._context = context;
    }

    addContexts(contexts: MessageContext[]) {
        const newContexts = [...this._context, ...contexts];

        // Deduplicate file contexts by path and branchId
        const fileMap = new Map<string, FileMessageContext>();
        // Deduplicate highlight contexts by path, start, end, and branchId
        const highlightMap = new Map<string, HighlightMessageContext>();
        const otherContexts: MessageContext[] = [];

        for (const context of newContexts) {
            if (context.type === MessageContextType.FILE) {
                const key = `${context.path}::${context.branchId}`;
                // Keep the most recent file context (last one wins)
                fileMap.set(key, context);
            } else if (context.type === MessageContextType.HIGHLIGHT) {
                const key = `${context.path}::${context.start}::${context.end}::${context.branchId}`;
                // Keep the most recent highlight context (last one wins)
                highlightMap.set(key, context);
            } else {
                otherContexts.push(context);
            }
        }

        this._context = [...Array.from(fileMap.values()), ...Array.from(highlightMap.values()), ...otherContexts];
    }

    addHighlightContext(path: string, content: string, start: number, end: number, branchId: string, displayName: string) {
        const highlightContext: HighlightMessageContext = {
            type: MessageContextType.HIGHLIGHT,
            path,
            content,
            displayName,
            start,
            end,
            branchId,
        };
        this.addContexts([highlightContext]);
    }

    async getContextByChatType(type: ChatType): Promise<MessageContext[]> {
        switch (type) {
            case ChatType.EDIT:
            case ChatType.CREATE:
            case ChatType.ASK:
                return await this.getChatEditContext();
            case ChatType.FIX:
                return this.getErrorContext();
```

## Overview

File located at `apps/web/client/src/components/store/editor/chat/context.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
