# Documentation: map.ts

## File Metadata
- **Path**: `packages/parser/src/template-node/map.ts`
- **Type**: TypeScript
- **Size**: 7905 bytes
- **Lines**: 255

## Source Preview

```ts
import type { TemplateNode } from '@onlook/models';
import { CoreElementType, DynamicType } from '@onlook/models';

import { getOidFromJsxElement } from '../code-edit/helpers';
import { isReactFragment } from '../helpers';
import { getExistingOid } from '../ids';
import type { NodePath, T } from '../packages';
import { t, traverse } from '../packages';
import { getAstFromContent } from '../parse';
import { createTemplateNode } from './helpers';

export function createTemplateNodeMap({
    ast,
    filename,
    branchId,
}: {
    ast: T.File;
    filename: string;
    branchId: string;
}): Map<string, TemplateNode> {
    const mapping = new Map<string, TemplateNode>();
    const componentStack: string[] = [];
    const dynamicTypeStack: DynamicType[] = [];

    traverse(ast, {
        FunctionDeclaration: {
            enter(path) {
                if (!path.node.id) {
                    return;
                }
                componentStack.push(path.node.id.name);
            },
            exit() {
                componentStack.pop();
            },
        },
        ClassDeclaration: {
            enter(path) {
                if (!path.node.id) {
                    return;
                }
                componentStack.push(path.node.id.name);
            },
            exit() {
                componentStack.pop();
            },
        },
        VariableDeclaration: {
            enter(path) {
                if (
                    !path.node.declarations[0]?.id ||
                    !t.isIdentifier(path.node.declarations[0].id)
                ) {
                    return;
                }
                componentStack.push(path.node.declarations[0].id.name);
            },
            exit() {
                componentStack.pop();
            },
        },
        CallExpression: {
            enter(path) {
                if (isNodeElementArray(path.node)) {
                    dynamicTypeStack.push(DynamicType.ARRAY);
                }
            },
            exit(path) {
                if (isNodeElementArray(path.node)) {
                    dynamicTypeStack.pop();
                }
            },
        },
        ConditionalExpression: {
            enter() {
                dynamicTypeStack.push(DynamicType.CONDITIONAL);
            },
            exit() {
                dynamicTypeStack.pop();
            },
        },
        LogicalExpression: {
            enter(path) {
                if (path.node.operator === '&&' || path.node.operator === '||') {
                    dynamicTypeStack.push(DynamicType.CONDITIONAL);
                }
            },
            exit(path) {
                if (path.node.operator === '&&' || path.node.operator === '||') {
                    dynamicTypeStack.pop();
                }
            },
        },
        JSXElement(path) {
            if (isReactFragment(path.node.openingElement)) {
                return;
            }

            const existingOid = getExistingOid(path.node.openingElement.attributes);
            if (!existingOid) {
```

## Overview

File located at `packages/parser/src/template-node/map.ts` in the Onlook repository.

---
**Generated**: 2025-11-15
