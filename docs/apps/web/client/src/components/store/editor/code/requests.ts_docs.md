# Documentation: requests.ts

## File Metadata
- **Path**: `apps/web/client/src/components/store/editor/code/requests.ts`
- **Type**: TypeScript
- **Size**: 6583 bytes
- **Lines**: 209

## Source Preview

```ts
import type {
    CodeDiff,
    CodeDiffRequest,
    CodeGroup,
    CodeMove,
    CodeRemove,
    CodeRemoveImage,
    CodeUngroup,
    EditTextAction,
    FileToRequests,
    GroupElementsAction,
    InsertElementAction,
    InsertImageAction,
    MoveElementAction,
    RemoveElementAction,
    RemoveImageAction,
    UngroupElementsAction,
    UpdateStyleAction,
    WriteCodeAction
} from '@onlook/models';
import { CodeActionType } from '@onlook/models';
import { getAstFromContent, getContentFromAst, transformAst } from '@onlook/parser';
import { getOrCreateCodeDiffRequest } from './helpers';
import { getInsertedElement } from './insert';
import { addTailwindToRequest } from './tailwind';

export async function processGroupedRequests(groupedRequests: FileToRequests): Promise<CodeDiff[]> {
    const diffs: CodeDiff[] = [];
    for (const [path, request] of groupedRequests) {
        const { oidToRequest, content } = request;

        const ast = getAstFromContent(content);

        if (!ast) {
            throw new Error('No ast found for file');
        }

        const original = await getContentFromAst(ast, content);
        transformAst(ast, oidToRequest);
        const generated = await getContentFromAst(ast, content);
        diffs.push({ original, generated, path });
    }
    return diffs;
}

export async function getStyleRequests({ targets }: UpdateStyleAction): Promise<CodeDiffRequest[]> {
    const oidToCodeChange = new Map<string, CodeDiffRequest>();

    for (const target of targets) {
        if (!target.oid) {
            throw new Error('No oid found for style change');
        }

        const request = await getOrCreateCodeDiffRequest(target.oid, target.branchId, oidToCodeChange);
        addTailwindToRequest(request, target.change.updated);
    }

    return Array.from(oidToCodeChange.values());
}

export async function getInsertRequests({
    location,
    element,
    pasteParams,
    codeBlock,
}: InsertElementAction): Promise<CodeDiffRequest[]> {
    const oidToCodeChange = new Map<string, CodeDiffRequest>();
    const insertedEl = getInsertedElement(element, location, pasteParams, codeBlock);

    if (!insertedEl.location.targetOid) {
        throw new Error('No oid found for inserted element');
    }

    const request = await getOrCreateCodeDiffRequest(
        insertedEl.location.targetOid,
        element.branchId,
        oidToCodeChange,
    );
    request.structureChanges.push(insertedEl);
    return Array.from(oidToCodeChange.values());
}

export async function getRemoveRequests({
    element,
    codeBlock,
}: RemoveElementAction): Promise<CodeDiffRequest[]> {
    const oidToCodeChange = new Map<string, CodeDiffRequest>();
    const removedEl: CodeRemove = {
        oid: element.oid,
        type: CodeActionType.REMOVE,
        codeBlock,
    };

    const request = await getOrCreateCodeDiffRequest(removedEl.oid, element.branchId, oidToCodeChange);
    request.structureChanges.push(removedEl);
    return Array.from(oidToCodeChange.values());
}

export async function getEditTextRequests({
    targets,
```

## Overview

File located at `apps/web/client/src/components/store/editor/code/requests.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
